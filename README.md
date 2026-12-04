# Repo Surgeon

![A magnifying glass inspects a globe made of source code. Review the change. Keep the context.](docs/assets/repo-surgeon-banner.png)

**Review pull requests with the surrounding code in view.** Open a GitHub PR, read its diff alongside the repository, and select **Code Review this PR**. Repo Surgeon gives the model the PR title, description, pinned diff and relevant source excerpts so you can judge whether the change solves the stated problem and where it needs work.

[Add RepoSurgeon to a GitHub repository](https://github.com/apps/reposurgeon/installations/new). Select your personal account and choose **Only select repositories**. The fix bot uses PR conversation commands to preview, approve and publish a tested suggestion. [Bot setup and commands](docs/learning/approved-fix-bot.md).

## Inside the workspace

- **Read the change.** Import a public GitHub repository, browse open or closed pull requests, and switch between unified and side-by-side diffs.
- **Follow the evidence.** A bounded dependency map helps select related source for the review. Browse files, branches and earlier commits to check a finding yourself.
- **Ask a follow-up.** Repository chat uses your saved snapshot and recent conversation. Reviews identify the PR revision they examined. Responses stream into the workspace with copyable code blocks.

### Tools and models

Repo Surgeon's Python **FastMCP** tools let the read-only agent list visible paths with `list_files`, read bounded excerpts with `read_file`, and locate matching code with `search_code`. They run in-process and enforce the registered repository boundary. A separate GitHub adapter retrieves PRs and diffs. [Read about the tool limits](docs/mcp/safe-search-tools.md).

Choose **DeepSeek V3.2** (`deepseek/deepseek-v3.2`, default) or **DeepSeek V4 Flash** (`deepseek/deepseek-v4-flash`, budget) in the composer. Live requests send selected repository context to OpenRouter using a backend-only key. Explicit simulation lets you try the interface without spending credits. [Model setup and context limits](docs/learning/pr-code-reviews.md).

Reviews are advisory. The review action reads source and saves the response to your session. For a GitHub inline suggestion, the optional [owner-approved fix bot](docs/learning/approved-fix-bot.md) can test the change and publish a commit to a dedicated branch after separate approval and Apply commands.

## Access modes and authentication foundation

The checked-in default is `local_trusted`: the API accepts loopback clients and
the existing bounded local-repository workflow remains available. It is not a
public deployment configuration. Set `REPO_SURGEON_ACCESS_MODE=public_authenticated`
only with runtime-injected OAuth and encryption settings,
`REPO_SURGEON_COOKIE_SECURE=true`, an exact `REPO_SURGEON_PUBLIC_ORIGIN`, and
`REPO_SURGEON_LOCAL_REPOSITORY_ACCESS=false`. The typed settings contract rejects
wildcard origins in every mode, and rejects unsafe callback URLs, incomplete
public configuration, and production use of local defaults.

Milestone 4.5C adds FastAPI-owned identity-only GitHub OAuth endpoints:
`GET /api/v1/auth/github/start`, `GET /api/v1/auth/github/callback`,
`GET /api/v1/auth/session`, and `POST /api/v1/auth/logout`. They use one-time,
browser-bound PKCE state and an opaque HttpOnly session cookie. GitHub tokens are
used only in process to retrieve a single safe profile snapshot and are never
persisted or sent to the browser. In secure public settings the cookie is
host-prefixed (`__Host-repo_surgeon_session`), Secure, HttpOnly, `SameSite=Lax`,
and has no persistent `Max-Age`. HTTP-only local development uses distinct,
non-prefixed cookie names; public mode and production reject insecure cookies.

Public mode still rejects every local-repository endpoint at the FastAPI boundary.
The frontend provides a GitHub identity journey at `/login`, `/auth/callback`, and
`/profile`, followed by a tenant-scoped read-only workspace at `/`. It uses the
FastAPI-owned opaque browser session and keeps its CSRF token only in component
memory. Repository connections are read-only and authenticated access is
owner-scoped.

The security rationale and required negative-test matrix are in the
[authentication ADR](docs/architecture/decisions/0010-github-authentication-and-tenancy-foundation.md)
and [threat model](docs/security/authentication-threat-model.md).

## Prerequisites

- Python 3.14.x and [uv](https://docs.astral.sh/uv/) 0.12.9.
- Node.js 22.22.2 or newer in the 22.x line and pnpm 10.8.x. The supported ranges are in [frontend/package.json](frontend/package.json).
- ripgrep 14.1 or newer for bounded repository search.
- curl for health checks.
- Docker Engine and Docker Compose only when starting local PostgreSQL.

Use the committed lockfiles. Do not update dependencies during setup.

## Start PostgreSQL and apply migrations

Repository registration persists records in PostgreSQL. Start the local database before starting the backend:

```sh
cp .env.example .env
docker compose up -d postgres
docker compose exec postgres pg_isready -U repo_surgeon -d repo_surgeon
cd backend
uv sync --locked
uv run alembic upgrade head
```

The default `REPO_SURGEON_DATABASE_URL` matches Compose. Set it only when connecting to a different local PostgreSQL database. `docker compose down` preserves data; `docker compose down -v` intentionally removes the local database volume.

## Start the backend

From the repository root:

```sh
cd backend
uv sync --locked
uv run uvicorn repo_surgeon.main:app --reload --host 127.0.0.1 --port 8000
```

With the checked-in `local_trusted` default, the API listens on `127.0.0.1:8000`
and rejects non-loopback clients. Repository metadata and source search are
unauthenticated within this local development trust boundary, so do not expose
the process through a proxy, container port, or non-loopback bind. In another
terminal, run the health checks:

```sh
curl --fail --silent --show-error http://127.0.0.1:8000/health/live
curl --fail --silent --show-error http://127.0.0.1:8000/health/ready
```

They return `{"status":"live"}` and `{"status":"ready"}`. Readiness remains dependency-free: it does not check PostgreSQL, repositories, a sandbox, or a provider. FastAPI documentation is available at <http://127.0.0.1:8000/docs>.

## Register a local repository

After migrations are applied, send an absolute path to an existing Git working tree. The API resolves symlinks and persists Git's canonical top-level root; repeated requests for the same worktree return the same record.

```sh
curl --fail --show-error \
  --request POST http://127.0.0.1:8000/repositories \
  --header 'content-type: application/json' \
  --data '{"path":"/absolute/path/to/a/git-working-tree"}'
```

Use the returned `id` to retrieve the record:

```sh
curl --fail --show-error http://127.0.0.1:8000/repositories/<id>
```

Invalid roots and malformed repository requests return `application/problem+json` with a stable `code`. Registration never reads source files or modifies the selected worktree.

## Start the frontend

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

Open <http://127.0.0.1:3000/login>. The browser uses same-origin `/api/*` URLs;
Next.js proxies them to FastAPI at `REPO_SURGEON_API_ORIGIN` (default:
`http://127.0.0.1:8000`). This includes the GitHub callback, so the HttpOnly,
`SameSite=Lax` session cookie remains usable after OAuth redirects. The callback
page resolves only the opaque browser session before showing the safe profile
projection at `/profile`. FastAPI always redirects callback completion to the
validated fixed frontend destination, rather than resolving it from an API-origin
relative path. Repository requests begin only after the workspace confirms the browser session;
the API enforces account ownership for repository and session reads.
