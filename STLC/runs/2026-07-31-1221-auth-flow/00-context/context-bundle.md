# Context Bundle — 2026-07-31-1221-auth-flow

## Ticket / Change Summary
This is a validation run of a new QA pipeline (STLC) targeting the authentication
backend of the `mcp-v7.7` visitor-management app. Scope: exercise and validate the
full auth flow implemented in `backend/Controllers/AuthController.cs` and
`backend/Services/AuthService.cs` — specifically login, password rules, OTP
verification, and session/audit logging. There is no external ticket system entry;
the free-text description supplied at invocation is the sole requirements source.

What the code actually does (read directly from source, for downstream
requirement-reader / code-reader use):

- **Login** (`POST /api/auth/login`, covers AC-BE-01/02/03/04/08): validates
  username/password/role are present; looks up user by username; checks account
  lockout (`AuthService.CheckAccountLockoutAsync`); authenticates via
  `AuthService.AuthenticateAsync` (BCrypt-verified password, work factor 12); on
  failure records a failed attempt and audit-logs `LOGIN_FAILED`; on success
  role-switches redirect URL (Admin→/dashboard, Receptionist→/visitor-entry,
  SecurityGuard→/gate-entry, default→/dashboard), creates a session, sets an
  HttpOnly/Secure/SameSite=Strict `session_token` cookie (30 min default, 7 days if
  `RememberMe`), resets login attempts, and audit-logs `LOGIN_SUCCESS`.
- **Account lockout**: 5 failed attempts (`MaxFailedAttempts` in `AuthService`, also
  mirrored as `PasswordRules.MaxLoginAttempts`) locks the account for 15 minutes
  (`LockoutDurationMinutes`); locked-login attempts audit-log `ACCOUNT_LOCKED` and
  return HTTP 403 with minutes remaining (rounded up).
- **Logout** (`POST /api/auth/logout`): validates session token cookie, invalidates
  the session, audit-logs `LOGOUT`, clears the cookie.
- **Session warning** (`GET /api/auth/session-warning`): static message, intended to
  fire at the 25-minute mark of a 30-minute session (no server-side timer logic
  visible in this endpoint — it just returns the message).
- **Forgot password / OTP request** (`POST /api/auth/forgot-password`): looks up
  user by email; if found, generates a 6-digit numeric OTP
  (`AuthService.GenerateOtpAsync`, expires in 10 minutes, max 3 attempts) and logs it
  via `ILogger` (TODO comment: email sending not implemented — OTP is never actually
  emailed); if not found, still returns 200 with a generic message to avoid user
  enumeration, and audit-logs `OTP_SENT`/`FAILURE` with a `reason: user_not_found`
  detail (note: this failure audit event still records the attempted email address).
- **OTP verification** (`POST /api/auth/verify-otp`): looks up latest OTP for user
  by exact code match, checks expiry, checks `InvalidAt` (already invalidated),
  checks attempt count against `MaxAttempts` (3) — invalidates OTP if exceeded —
  then marks `VerifiedAt`. Audit-logs `OTP_VERIFIED` or `OTP_FAILED`.
- **Reset password** (`POST /api/auth/reset-password`): requires email, OTP,
  newPassword, confirmPassword all present and newPassword==confirmPassword;
  re-verifies OTP (calls `VerifyOtpAsync` again — a second, independent verification
  from the `/verify-otp` call); validates password complexity via
  `PasswordService.IsPasswordComplex`; checks against last 5 passwords
  (`PasswordHistory`, via `PasswordService.IsPasswordHistoryAsync`); on success
  stores the old hash into `PasswordHistory`, re-hashes and updates the user's
  password, invalidates **all** sessions for that user, clears the requesting
  session cookie, and audit-logs `PASSWORD_RESET` `SUCCESS`/`FAILURE`.

Notable implementation detail for test design: there are **two different password
complexity checks** in the codebase that disagree:
- `Backend.Constants.PasswordRules.IsValidPassword(string)` — regex-based,
  restricts the "special character" set to `@$!%*?&` only, min length 8 — but this
  method appears **unreferenced** by the controller/service call sites inspected.
- `Backend.Services.PasswordService.IsPasswordComplex(string)` — the method actually
  invoked from `AuthController.ResetPassword` — accepts a much broader special
  character set (`!@#$%^&*()_+=\-\[\]{}|:;<>?,./` and even a literal space) and does
  not use `PasswordRules.IsValidPassword` or its regex at all.
This is a functional discrepancy worth surfacing to requirement-reader/code-reader:
a password like `Abcdef1^` would pass `IsPasswordComplex` (has `^`) but fail
`IsValidPassword`'s regex (which lacks `^` in its allowed set) — yet only
`IsPasswordComplex` is actually enforced at the `/reset-password` endpoint. There is
no visible `/register` or `/change-password` (while authenticated) endpoint in this
controller, so `PasswordRules.IsValidPassword` may be dead code or used elsewhere
not covered by this ticket's scope.

Other details relevant to test design:
- OTP is a 6-digit numeric string generated with `System.Random` (not a
  cryptographically secure RNG) — worth flagging for a security-minded test pass,
  though out of explicit ticket scope.
- Audit log `Details` field is optional JSON (`AuditLog.Details`), populated only
  for a few events (e.g., OTP-not-found reason, invalid-OTP-on-reset reason).
- `GetIpAddress()` / `GetUserAgent()` read from `HttpContext.Items["IpAddress"]` /
  `["UserAgent"]`, presumably populated by upstream middleware not included in the
  files reviewed for this bundle (not found in Controllers/Services/Models scanned).
- Session duration constants are duplicated in three places with matching values
  (`AuthService`: `OtpExpirationMinutes=10`/`MaxOtpAttempts=3`;
  `SessionService`: `DefaultSessionDurationMinutes=30`/`RememberMeSessionDurationDays=7`;
  `PasswordRules`: mirrors most of the same numbers) — all currently consistent, but
  a magic-number/DRY smell that could cause future drift.

## Source Links
- No ticket URL / GitHub issue reference was provided for this run. The sole
  input is the free-text ticket description supplied in the invocation prompt
  (quoted above, under "Ticket / Change Summary").

## Target Repo Notes
- Target repo root: `D:\Gen-Ai\Gen-Ai\visiter\mcp-v7.7`
- **No `README.md` or `CLAUDE.md` exists at the repo root** (only `README.md` files
  found were inside `frontend/node_modules/**`, which are third-party package docs,
  not project docs).
- The repo does contain a `.github/agents/` directory (numbered agent specs:
  `01-orchestrator.md` … `13-github-agent.md`, including a `02-context-gatherer.md`
  counterpart to this very agent) and a `.github/stacks/` directory with per-stack
  convention docs, including `.github/stacks/backend/dotnet-aspnet.md`. These
  suggest this app was itself scaffolded/generated by a similar internal
  agent-pipeline tool, but they are that pipeline's authoring conventions, not
  end-user/project documentation, so they were not treated as authoritative project
  docs — flagged under Gaps below in case requirement-reader wants to consult them.
- Stack, inferred directly from source: **ASP.NET Core (.NET 8, `net8.0`)** backend
  (`backend/bin/Debug/net8.0/*` build artifacts present), **Entity Framework Core
  with Npgsql** (PostgreSQL) for persistence (`Microsoft.EntityFrameworkCore`,
  `Npgsql.EntityFrameworkCore.PostgreSQL` present in build output), **BCrypt.Net-Next**
  for password hashing, Swashbuckle for OpenAPI/Swagger. Frontend exists under
  `frontend/` (React + TypeScript + Vite + Vitest + Testing Library, per
  `node_modules` contents: `@vitejs/plugin-react`, `@vitest/*`,
  `@testing-library/*`) but is out of scope for this ticket (backend-only per the
  ticket description).
- Relevant auth-domain files read in full:
  - `backend/Controllers/AuthController.cs` — endpoints: `login`, `logout`,
    `session-warning`, `forgot-password`, `verify-otp`, `reset-password`.
  - `backend/Services/AuthService.cs`, `IAuthService.cs` — authentication, lockout,
    OTP generation/verification, password reset orchestration.
  - `backend/Services/PasswordService.cs`, `IPasswordService.cs` — hashing
    (BCrypt, work factor 12), complexity check, password-history check.
  - `backend/Services/SessionService.cs`, `ISessionService.cs` — session
    create/validate/extend/invalidate(-all).
  - `backend/Services/AuditService.cs`, `IAuditService.cs` — single
    `LogEventAsync` writing to `AuditLog` table.
  - `backend/Models/User.cs`, `LoginAttempt.cs`, `OtpCode.cs`,
    `PasswordHistory.cs`, `Session.cs`, `AuditLog.cs` — EF entities backing the
    above.
  - `backend/Constants/PasswordRules.cs` — numeric policy constants + an unused
    `IsValidPassword` regex validator (see discrepancy noted above).
  - `backend/Constants/ErrorMessages.cs` — user-facing error/status strings,
    referenced throughout the controller.
- No test framework was found configured for the backend in the files inspected
  (no `*.Tests.csproj`, no xUnit/NUnit/MSTest references seen in the Services/
  Controllers/Models/Constants folders scanned); this should be confirmed by
  code-reader against the full solution file(s), which were not enumerated here.

## Prior Run Notes
None — first run for this change. No `runs/` directory exists in the target repo
(`D:\Gen-Ai\Gen-Ai\visiter\mcp-v7.7\runs` was checked and does not exist), and no
`runs/baselines/` or prior `runs/<run-id>/` directories were referenced in the
invocation for this STLC run.

## Gaps / Missing Inputs
- No `README.md` or `CLAUDE.md` at the target repo root — stack and conventions
  above were inferred from source code and build output rather than documented
  project guidance.
- No formal ticket/issue system reference was supplied — this run's requirements
  trace only to the free-text description in the invocation prompt. Downstream
  requirement-reader should treat that description, plus the AC-BE-xx acceptance
  criteria labels already embedded as code comments in `AuthController.cs`
  (AC-BE-01 through AC-BE-08), as the requirements source.
- `PasswordRules.IsValidPassword` (regex-based complexity check) appears unused by
  any call site found in `Controllers/`, `Services/`, so its intended consumer is
  unknown — flagged above as a functional discrepancy against the method that is
  actually enforced (`PasswordService.IsPasswordComplex`).
- `GetIpAddress()`/`GetUserAgent()` in `AuthController` depend on
  `HttpContext.Items["IpAddress"]`/`["UserAgent"]` being populated by middleware
  that was not located during this scan (not present in Controllers/Services/
  Models/Constants) — its behavior (e.g., what "Unknown" fallback implies for
  audit-log correctness) was not verified.
- Did not enumerate the full backend solution/project structure (e.g.,
  `Program.cs`/`Startup.cs`, DI registration, `AppDbContext`, any existing test
  projects, or a `.csproj`/`.sln`) — only the files explicitly named in the task
  (Controllers/AuthController.cs, Services/AuthService.cs, Models/*.cs,
  Constants/*.cs) plus the directly-related service files
  (PasswordService/SessionService/AuditService and their interfaces) needed to
  understand those two files' collaborators. code-reader should do a fuller sweep
  if it needs DI wiring, middleware, or existing test coverage.
- `.github/agents/*.md` and `.github/stacks/backend/dotnet-aspnet.md` in the target
  repo look like they could contain authoritative stack/convention notes for this
  codebase (it appears to have been generated by a similar agent pipeline) but were
  not opened/read in detail for this bundle — noted here in case requirement-reader
  or code-reader wants to consult them for conventions.
