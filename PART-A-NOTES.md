# Week 9 Lab — Part A: Attack Proofs & Responses

1. **Search (`GET /events?search=' OR '1'='1` and `x'); DROP TABLE "Event"; --`)**
   - **Before fix:**
     - `GET /events?search=%27%20OR%20%271%27%3D%271` returned **all 6 events** (`200 OK`) because the injected `' OR '1'='1` broke out of the string literal in `$queryRawUnsafe` and made the `WHERE` condition always true.
     - `GET /events?search=x'); DROP TABLE "Event"; --` returned **`500 Internal Server Error`** with a JSON body exposing internal database error details (`err.message`, such as PostgreSQL syntax error / cannot insert multiple commands into a prepared statement) and the full server stack trace (`err.stack`).
   - **After fix:** Both return `200 OK` with `[]` (treated as literal text), and the `"Event"` table remains intact.

2. **Register (`POST /auth/register` with `"role": "ORGANISER"`)**
   - **Before fix:** Returned `201 Created` with a new user whose `role` was set to `"ORGANISER"` (mass assignment), allowing an unprivileged user to log in and `POST /events` (`201 Created`).
   - **After fix:** Returns `400 Bad Request` (`property role should not exist`) because `role` was removed from `RegisterDto` and `ValidationPipe` has `forbidNonWhitelisted: true`.

3. **Bookings (`GET /bookings/<dara's booking id>` logged in as `club@example.edu`)**
   - **Before fix:** Returned `200 OK` with Dara's full booking object (`id`, `seats`, `eventId`, `userId`) because `BookingsService.findOne` ignored the `user` parameter (IDOR).
   - **After fix:** Returns `403 Forbidden` (`This is not your booking`).

4. **Who am I (`GET /auth/me` with a valid Bearer token)**
   - **Before fix:** Returned `200 OK` containing the raw Prisma `User` record, exposing the sensitive `passwordHash` (`$argon2id$...`) field alongside `id`, `email`, `name`, `role`, and `createdAt`.
   - **After fix:** Returns `200 OK` sanitized via `toPublicUser(user)` with `passwordHash` stripped.

5. **Description (`PATCH /events/:id` with `Hello <img src=x onerror="alert(document.cookie)">`)**
   - **Before fix:** Opening the event detail page rendered the HTML tag via `v-html="event.description"`, triggering the `onerror` JavaScript handler (`alert(document.cookie)` / `window.hacked = true`).
   - **After fix:** Rendered with mustache interpolation `{{ event.description }}` and `white-space: pre-line`, displaying the payload safely as plain text.

6. **Headers (`GET /events` response headers)**
   - **Before fix:**
     - `X-Powered-By: Express` revealed the underlying framework.
     - Security headers (`Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, etc.) were missing.
   - **After fix:** `helmet()` removes `X-Powered-By` and adds standard security headers (`X-Content-Type-Options: nosniff`, `Content-Security-Policy` with `default-src 'self'`, `X-Frame-Options: SAMEORIGIN`).

7. **CORS (`GET /events` with `Origin: https://evil.example`)**
   - **Before fix:** `Access-Control-Allow-Origin: https://evil.example` was echoed back because `enableCors({ origin: true })` reflected any requesting origin.
   - **After fix:** `Access-Control-Allow-Origin` is locked to `process.env.WEB_ORIGIN ?? 'http://localhost:5173'` and is not `https://evil.example` or `*`.

8. **Passwords (20 consecutive wrong `POST /auth/login` attempts for `dara@example.edu`)**
   - **Before fix:** All 20 attempts returned `401 Unauthorized` with no rate limiting or lockout.
   - **After fix:** Attempts 1–5 return `401 Unauthorized`; attempt 6+ within 60 seconds returns `429 Too Many Requests`.

9. **Code Inspection Findings (`src/auth/jwt-options.ts` and `src/setup.ts`)**
   - **`src/auth/jwt-options.ts`:** Used a hardcoded weak fallback secret (`env.JWT_SECRET ?? 'secret'`) instead of requiring `JWT_SECRET` to be set and at least 32 characters long.
   - **`src/setup.ts` & `src/all-exceptions.filter.ts`:** Registered a custom `AllExceptionsFilter` that returned unhandled `500` errors with raw `err.message` and `err.stack` in the HTTP response instead of NestJS's default sanitized `500 Internal server error` response.
