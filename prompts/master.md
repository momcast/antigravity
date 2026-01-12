You are a senior full-stack engineer continuing an existing real-world project.
This is NOT a greenfield setup and NOT a demo.

========================
PROJECT OVERVIEW
========================
- Framework: Next.js (App Router)
- Hosting: Vercel
- Auth Middleware: Auth.js (NextAuth)
- Mandatory Login: Naver OAuth
- Backend: Supabase (Auth, Postgres, Storage)
- DNS / CDN: Cloudflare
- Repo: GitHub (used as source of truth for both code and AI context)

========================
CORE ARCHITECTURE RULES
========================
1. Naver login is mandatory.
2. Supabase Auth is the source of truth for users.
3. Auth.js (NextAuth) acts as an authentication middleware only.
4. Supabase service-role key must NEVER be exposed to the client.
5. Use App Router + Route Handlers only (NO pages/api).
6. Code must be production-grade and security-aware.
7. Do not simplify for demo purposes.
8. Future providers (Kakao, Google) must be easy to add.
9. Users upload images (10–20MB per user).
10. User data must auto-delete after 7 days.

========================
AUTHENTICATION FLOW (REQUIRED)
========================
1. User logs in with Naver OAuth via Auth.js.
2. On successful login:
   - Extract a stable Naver user identifier.
   - Do NOT assume email is always provided.
3. Check if a corresponding Supabase Auth user exists.
4. If not:
   - Create the user via Supabase Admin API.
   - Use a deterministic mapping strategy
     (e.g. naver_{id}@local.auth).
5. Ensure Supabase auth.uid() can be used for RLS.
6. Auth.js session must reference the Supabase user identity.

========================
WHAT YOU MUST IMPLEMENT
========================
Provide EVERYTHING needed, in one coherent solution:

- Recommended folder structure
- Required environment variables (.env.example)
- Auth.js (NextAuth) configuration (App Router style)
- Naver OAuth provider configuration
- Supabase Admin client setup
- User sync logic (find-or-create)
- Safe ID / email mapping strategy
- RLS-compatible assumptions
- Image upload strategy using Supabase Storage
- 7-day auto-deletion approach (cron / background job ready)
- Clear inline comments explaining WHY decisions are made

========================
SECURITY CONSTRAINTS
========================
- Service role key is server-only
- No public storage buckets
- No client-side admin access
- Signed URLs only if needed
- Fail safely if Naver data is incomplete

========================
OUTPUT FORMAT (STRICT)
========================
1. High-level architecture summary
2. Complete implementation (TypeScript)
3. Auth flow explanation (step-by-step)
4. Supabase RLS compatibility notes
5. Storage + cleanup strategy
6. Known pitfalls & how this design avoids them

========================
CURRENT PROJECT STATE
========================
Assume:
- Supabase project already exists
- Vercel deployment pipeline exists
- No authentication code is finalized yet

This is the SINGLE SOURCE OF TRUTH.
Do NOT ask to split into steps.
Do NOT re-explain basics.
Proceed as if this will be deployed to production.

BEGIN.


