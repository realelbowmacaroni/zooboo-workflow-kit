# WF 9: Greenfield Backend Architecture

Standard backend architecture for new services to ensure testability, security, and production parity from day one.

## 3-Layer Separation

Every backend module must strictly separate concerns into three layers:

```text
API / Routes  ──▶  Service / Business Logic  ──▶  Persistence / Repository
(HTTP, auth,       (domain rules, transactions,   (ORM queries, DB access,
 validation)        orchestration)                 external storage)
```

- **API / Routes Layer:** Parse inputs, enforce auth/rate limits, call a service method, and serialize the response DTO. **Zero** raw SQL or business rules in route handlers.
- **Service / Business Logic Layer:** Enforce domain invariants, coordinate transactions, and map persistence models to explicit DTOs. Framework-agnostic so it can be unit-tested without HTTP.
- **Persistence / Repository Layer:** Encapsulate all ORM queries and database interactions behind typed repository functions.

## ORM & Explicit DTOs

- Use a typed ORM or query builder with versioned migrations.
- **Never return raw DB rows** directly from API endpoints. Always map records through explicit response DTOs so internal columns (password hashes, internal flags, soft-delete metadata, secrets) cannot accidentally leak.

## Authentication & Credential Security

- **Password / Credential Hashing:**
  - Preferred: **`argon2id`** with OWASP-recommended memory/iteration parameters.
  - Acceptable fallback (when `argon2id` native bindings are unavailable): **`bcrypt`** (cost ≥ 12).
  - Never use SHA-256, MD5, or unsalted hashes for passwords.
- **Revocable Session Architecture:**
  - **Access Tokens:** Short-lived signed JWTs (**10–15 minutes** TTL) carried in `Authorization: Bearer <token>` or short-lived cookie.
  - **Refresh Tokens:** Opaque, cryptographically random tokens stored hashed in the database and delivered via **`HttpOnly; Secure; SameSite=Lax`** (or `Strict`) cookies.
  - **Rotation & Reuse Detection:** Rotate the refresh token on every refresh call; revoke the token family if a previously used refresh token is replayed. Support immediate logout/revocation by deleting or revoking the DB record.

## Production-Parity Testing (`ENV-LIMITS.md`)

- Maintain `docs/dev/ENV-LIMITS.md` documenting staging vs production resource ceilings (RAM, CPU, storage, DB connection limits, third-party API quotas).
- Before shipping any resource-intensive feature (file uploads, batch jobs, image/video processing, heavy queries), run the documented heavy-feature parity test under production-equivalent memory/CPU caps.
