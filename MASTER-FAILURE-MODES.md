# Master Failure Modes Reference

> **Purpose:** Paste relevant sections into any project's `CLAUDE.md` or `docs/` folder so Claude Code (or any AI agent) doesn't get stuck on problems you've already solved.
>
> **How to use:** Copy the failure modes relevant to your project. Add project-specific details (URLs, keys, schemas) to make them actionable.

---

## Table of Contents

1. [Scaffold Methodology](#scaffold-methodology)
2. [Deployment & Build Failures](#deployment--build-failures)
3. [Authentication & Token Management](#authentication--token-management)
4. [Git & GitHub Operations](#git--github-operations)
5. [Environment Variables & Configuration](#environment-variables--configuration)
6. [Dependency & Package Management](#dependency--package-management)
7. [API Integration Failures](#api-integration-failures)
8. [TypeScript Compilation Errors](#typescript-compilation-errors)
9. [Debugging Patterns](#debugging-patterns)
10. [Cursor / Claude Code Specific](#cursor--claude-code-specific)
11. [Prevention Strategies & Checklists](#prevention-strategies--checklists)

---

## Scaffold Methodology

The repeatable process for turning any stuck project into a "least human in the loop" build.

### File Structure

```
my-project/
├── CLAUDE.md                    # Job description: what to build, tech stack, structure, self-healing rules, validation checklist
├── docs/
│   ├── AUTH.md                  # Auth flows, token patterns, failure recovery
│   ├── API.md                   # API specs, endpoints, required headers
│   ├── SCHEMA.md                # Database/Airtable schemas, self-healing field logic
│   └── ARCHITECTURE.md          # System design, data flow diagrams
├── .claude/
│   └── commands/
│       └── build.md             # Step-by-step build order for `claude /build`
├── scripts/
│   └── preflight.sh             # Pre-build checks, auto-fixes, single human instruction if stuck
└── .cursorrules                 # Project-specific patterns for Cursor agent
```

### The 5-Step Process

**Step 1: Split knowledge into focused docs** — one file per hard problem, not one massive CLAUDE.md.

**Step 2: Encode every failure mode you've already hit** — every time you got stuck becomes an instruction the AI follows so it doesn't get stuck the same way.

**Step 3: Make preflight handle the human stuff** — check env vars (try 1Password CLI first), validate connectivity, auto-generate secrets, only stop with ONE specific instruction when truly needed.

**Step 4: Write self-healing rules into CLAUDE.md** — "if X happens, do Y" rules that keep the agent from stopping:
```
- If npm run build has TypeScript errors → fix them and rebuild
- If shadcn fails → fallback to manual component files
- If API returns invalid_grant → mark needs_reauth, keep building other parts
- If database field missing → use defaults, don't crash
```

**Step 5: Define a validation checklist it can't skip** — concrete checks at the bottom of CLAUDE.md (`npm run build` exits 0, specific curl commands return JSON, pages render). Agent loops until all pass.

### Core Principle

> Your past failures are the training data for the automation. Everything you learned by getting stuck becomes an instruction the AI follows so it doesn't get stuck the same way.

---

## Deployment & Build Failures

### Stale Deployments Blocking New Code

**Symptom:** New code pushed but old behavior persists. Previous deployment shows "Running..." for hours.

**Cause:** Stuck deployment prevents new deploys from going live.

**Fix:**
- **Railway:** Click three dots (⋮) → Cancel/Remove stuck deployment → Force redeploy
- **Vercel:** Deployments tab → Cancel build → Redeploy

**Self-healing rule:** `If deployment age > 30 minutes and still "Running", cancel and redeploy.`

### Environment Variables Not Updating After Changes

**Symptom:** Changed variables in platform dashboard but app still uses old values.

**Cause:** Platforms don't auto-redeploy when env vars change.

**Fix:** Always redeploy after updating environment variables.

**Self-healing rule:** `After any env var change, trigger a new deployment before testing.`

### Build Fails Due to Missing/Deleted Imports

**Symptom:** `Could not resolve "./foretrust/pages/ForetrustDashboard" from file: /vercel/path0/src/App.tsx`

**Cause:** File or folder was deleted but imports still reference it.

**Fix:** Remove or comment out the import in the referencing file. Push and redeploy.

**Self-healing rule:** `If build fails with "Could not resolve" → find and remove the broken import → rebuild.`

### npm Audit Vulnerabilities

**Symptom:** Security warnings during install or build.

**Cause:** Upstream dependencies have known vulnerabilities.

**Fix:** `npm audit fix` for safe fixes. `npm audit fix --force` for breaking changes (test after). Accept moderate vulnerabilities in dev; fix critical ones in production.

**Self-healing rule:** `Don't let audit warnings block progress. Fix critical, accept moderate.`

### Railway Cron Jobs Stuck "Running"

**Symptom:** Cron execution shows "Running..." for hours with no stop button.

**Cause:** Railway doesn't expose a stop button for stuck cron executions.

**Fix:** Redeploy the cron service (kills stuck execution). If that fails, delete and recreate the cron service (it's just a curl container — 30 seconds to rebuild).

---

## Authentication & Token Management

### OAuth Refresh Token — "invalid_grant" Error

**Symptom:** `invalid_grant` or `Unknown or invalid refresh token` when calling token endpoint.

**Cause:** Refresh token was already consumed (single-use rotation) or expired.

**Fix:** Extract fresh token from browser localStorage immediately after login. For LTK: `auth._refresh_token.auth0` in localStorage — copy before ANY page refresh.

**Self-healing rule:** `If API returns invalid_grant → mark needs_reauth in database → continue building other parts → surface "Re-auth needed" message to human.`

### Token Refresh Race Conditions

**Symptom:** Multiple API calls fail simultaneously, all trying to refresh the same token.

**Cause:** Concurrent requests trigger concurrent refresh attempts. First succeeds, rest get `invalid_grant` because old token is consumed.

**Fix:** Implement mutex pattern — queue refresh requests, return single promise:

```javascript
let refreshPromise = null;
const ensureValidToken = async () => {
  if (needsRefresh(token)) {
    if (!refreshPromise) {
      refreshPromise = refreshToken().finally(() => { refreshPromise = null; });
    }
    return refreshPromise;
  }
  return token;
};
```

### Token Persistence for Rotating Refresh Tokens

**Symptom:** Token works once but fails on next automated run.

**Cause:** New refresh token issued with each refresh but not stored.

**Fix:** Implement token persistence loop:
1. Read current refresh token from store (Airtable, Notion, Google Sheets)
2. Call token endpoint
3. **Immediately write new refresh token back** before doing anything else
4. Then use access token for API calls

**Self-healing rule:** `After every token refresh, persist the new refresh token BEFORE making any API calls.`

### Tokens Work in Browser but Fail in Automation

**Symptom:** API calls succeed in browser Network tab but fail from code with 403 or 401.

**Cause:** Missing headers. Many APIs require multiple auth headers (not just Bearer token).

**Fix:** Capture ALL headers from a working browser request (Network tab → right-click → Copy as cURL). Replicate exactly.

**LTK Example:** Requires BOTH `Authorization: Bearer {access_token}` AND `x-id-token: {id_token}`.

### LTK Specific Auth Reference

```
Auth URL:     https://creator-auth.shopltk.com/authorize
Token URL:    https://creator-auth.shopltk.com/oauth/token
Client ID:    iKyQz7GfBMBPqUqCbbKSNBUlM2VpNWUT
Client Secret: (empty — PKCE doesn't need one)
Scope:        openid profile email offline_access
Grant Type:   PKCE (no client secret)
Flow:         OAuth 2.0 + PKCE + Rotating Refresh Tokens
Difficulty:   Very Hard (~3% of apps use this pattern)
```

**Why LTK is painful:** PKCE (no static secret) + Auth0 (third-party quirks) + Rotating refresh tokens (one-time use) + Multiple required headers.

### API Key Exposure

**Symptom:** Keys visible in git history, committed .env files.

**Cause:** Hardcoded secrets or .env files not in .gitignore.

**Fix:** Use Doppler/Infisical for secret management. Add `.env*` to .gitignore. Rotate any exposed keys immediately.

**Prevention:** Never commit secrets. Use platform environment variables for deployment.

---

## Git & GitHub Operations

### "Permission denied" on git push

**Cause:** SSH keys not configured, wrong repo permissions, HTTPS vs SSH mismatch.

**Fix:** Use `gh auth login` for GitHub CLI auto-auth. Or configure SSH keys.

### Working on Wrong Branch / Outdated Code

**Cause:** Forgot to `git pull` before starting work.

**Fix:** Always `git pull origin main` before coding.

**Alias:** `alias start="git pull origin main"`

### Code Out of Sync Between Multiple Computers

**Cause:** Uncommitted changes on Computer A, new work on Computer B.

**Fix:** Always commit + push before switching computers.

**Alias:** `alias done="git add . && git commit -m 'WIP: saving progress' && git push origin main"`

**Auto-push option (cron):**
```bash
*/30 * * * * cd ~/Projects/my-project && git add . && git commit -m "Auto-save $(date)" && git push origin main 2>/dev/null
```

### Lost Work From Not Pushing

**Cause:** Local commits never pushed to GitHub.

**Fix:** Push after every commit. Or use auto-push cron (above).

### NEVER Use Cloud Sync for Code

Google Drive / Dropbox / iCloud + code projects = disaster:
- Sync conflicts corrupt files
- `node_modules` (thousands of tiny files) constantly syncing, slowing everything
- `.git` folder gets corrupted by cloud sync

**GitHub IS your cloud sync.** Pull → Work → Commit → Push. That's it.

### Multiple Repos for One Project

**Cause:** Creating new repo for each attempt or feature.

**Fix:** One project = one repo. Use branches for features.

**Hierarchy:** Account → Repo → Branches → Commits

---

## Environment Variables & Configuration

### "Cannot read property of undefined" for Env Vars

**Cause:** Variable not set or misspelled (case-sensitive).

**Fix:** Check `.env` file exists. Variable names match exactly.

**Debug:** `console.log(Object.keys(process.env).filter(k => k.includes('SUPABASE')))` to find available vars.

### Env Vars Not Loading

**Cause:** Wrong .env file name or location.

**Fix by framework:**
- **Next.js:** uses `.env.local`
- **Vite:** uses `.env` (client vars must start with `VITE_`)
- **Node:** uses `.env` with `dotenv` package

### Vercel Env Var Format Error

**Symptom:** `net::ERR_NAME_NOT_RESOLVED` with corrupted URL like `hfiftninoufdidtqzviv.ant_type=password`

**Cause:** Pasting `VITE_SUPABASE_URL=https://...` as the value instead of just `https://...`. The variable NAME goes in the name field, the VALUE goes in the value field — don't include `NAME=` in the value.

**Fix:** Edit the variable, remove the `VARIABLE_NAME=` prefix from the value field. Redeploy.

### Cross-Platform Integration Conflicts

**Symptom:** Extra environment variables appearing from Railway/Vercel integration.

**Cause:** Connecting Railway integration to Vercel injects Railway's backend variables into the frontend.

**Fix:** Disconnect the integration. Keep only frontend vars (`VITE_*`) in Vercel. Backend vars stay in Railway only.

### Database Connection String Issues

**Cause:** Special characters not URL-encoded, wrong format.

**Fix:** Use connection string from platform dashboard exactly as provided.

**Supabase format:** `postgresql://postgres:[password]@[host]:5432/postgres`

### .env Files Out of Sync Between Computers

**Cause:** .env not committed (correctly), manual updates on one machine.

**Fix:** Use Doppler/Infisical for centralized secret management. Never rely on local .env files for multi-device work.

---

## Dependency & Package Management

### "Package not found" Errors

**Cause:** Typo in package name, package doesn't exist, wrong registry.

**Fix:** Search npmjs.com for correct package name.

**Real example:** `@modelcontextprotocol/server-notion` doesn't exist → use `@notionhq/notion-mcp-server`

### Peer Dependency Conflicts

**Cause:** Package requires specific version of another package.

**Fix:** `npm install --legacy-peer-deps` or upgrade conflicting packages.

### Missing Global CLI Tools

**Cause:** Tool not installed globally, not in PATH.

**Fix:** `npm install -g <package>` or use `npx <package>`.

**Common CLIs needed:** vercel, railway, supabase, gh (GitHub CLI)

### shadcn Component Installation Fails

**Cause:** Missing dependencies, wrong project structure.

**Fix:** Fallback to manual component creation — copy from shadcn docs directly.

**Self-healing rule:** `If shadcn CLI fails → create component manually in src/components/ui/ → continue.`

---

## API Integration Failures

### CORS Errors

**Symptom:** `CORS policy blocked` in browser console.

**Cause:** API doesn't allow requests from your domain.

**Fix:** Proxy requests through your backend. Or configure CORS on the API server.

**Self-healing rule:** `Always use backend for third-party API calls. Never call external APIs directly from frontend.`

### "ERR_NAME_NOT_RESOLVED"

**Cause:** Invalid URL, deleted service, DNS not propagated.

**Fix:** Verify URL exists and service is running.

**Real example:** Deleted Supabase project but Vercel still has old project URL in env vars.

### 403 "Key not authorised"

**Cause:** Wrong API key, missing required headers.

**Fix:** Capture working request from browser Network tab (right-click → Copy as cURL). Replicate ALL headers exactly.

### 429 Too Many Requests

**Cause:** Exceeded API rate limits.

**Fix:** Implement exponential backoff and request queuing:

```javascript
const backoff = async (fn, retries = 3) => {
  for (let i = 0; i < retries; i++) {
    try { return await fn(); }
    catch (e) {
      if (e.status !== 429 || i === retries - 1) throw e;
      await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000));
    }
  }
};
```

---

## TypeScript Compilation Errors

### "Type X is not assignable to type Y"

**Cause:** Incorrect type definitions, missing type guards.

**Quick fix:** `// @ts-nocheck` at top of file (temporary).

**Real fix:** Add proper type assertions, fix type definitions.

### "Cannot find name" (e.g., localStorage, window)

**Cause:** Browser APIs referenced in Node.js context (SSR/build time).

**Fix:** Guard with `typeof window !== 'undefined'`:

```typescript
if (typeof window !== 'undefined') {
  localStorage.setItem('key', 'value');
}
```

### Code Works in Dev but Fails in Production Build

**Cause:** TypeScript strict mode differences, missing type checks.

**Fix:** Run `npm run build` locally before pushing. Fix errors incrementally.

**Nuclear option for blockers:** `typescript: { ignoreBuildErrors: true }` in next.config.js (temporary — fix properly later).

---

## Debugging Patterns

### The Systematic Protocol

1. **Analyze stack trace** — identify actual problem location
2. **Trace execution path** across files
3. **Identify root cause** (logic bug, race condition, missing validation)
4. **Explain WHY** the bug occurred (architecture gap, edge case)
5. **Fix root cause**, not symptom
6. **Add tests** to prevent regression
7. **Update CLAUDE.md** with learnings

### Anti-Patterns to Avoid

- ❌ Adding try-catch without understanding the root cause
- ❌ Changing multiple things at once ("which one fixed it?")
- ❌ Assuming "the library has a bug"
- ❌ Adding retry logic without understanding why it fails
- ❌ "Let me add logging and see what happens" (read the code first)

### Signs of Real Root Cause Analysis

- ✅ "The validation happens after the race condition window"
- ✅ "Redis connection drop creates cache miss interpreted as valid"
- ✅ "Type mismatch between API contract and implementation"
- ✅ "Queue isn't processing in order, causing state corruption"

### Logging Best Practices

- Use `flush=True` on Python prints (Railway buffers output)
- Single-line prints to avoid log splitting across platforms
- Include version/diagnostic markers: `print(f"[module] v2 called for {id}", flush=True)`
- Log environment details and request IDs for tracing

### Can't Reproduce Bug Locally

**Cause:** Environment differences, missing data, timing issues.

**Fix:** Capture production state. Replicate exact conditions. Check if deployed code is actually the latest version (common gotcha).

---

## Cursor / Claude Code Specific

### Agent Makes Same Mistake Repeatedly

**Cause:** Insufficient context, unclear instructions.

**Fix:** Be more specific. Provide examples. Use Plan Mode (shift+tab in Cursor). Create `.cursorrules` with project-specific patterns.

### "Serialization error in aiserver"

**Cause:** Cursor AI service internal error.

**Fix:** Restart Cursor → Reload Window (Ctrl+Shift+P → Reload Window).

**Backup:** Use Claude.ai web when Cursor AI fails.

### Claude Code + Cursor Workflow

Best setup: Run Claude Code in Cursor's terminal for the self-correcting build loop (writes code → runs it → fixes errors → repeats). Use Cursor for:
- Viewing files side-by-side
- Quick inline edits (cmd+K)
- Diff view for reviewing changes
- Git integration through UI

**Rule:** Don't have Cursor's agent AND Claude Code editing the same file simultaneously.

### MCP Servers Not Connecting

**Symptom:** "Server disconnected" in Claude Desktop settings.

**Cause:** Node.js not in PATH, extension file missing/corrupted, permissions issue.

**Debug:**
```bash
node --version                    # Verify Node installed
ls -la "/path/to/server/index.js" # Verify file exists
node /path/to/server/index.js     # Run manually to see error
```

**Fix:** Check logs folder. Run server manually to see actual error. MCP configs are local per computer — they don't auto-sync.

---

## Prevention Strategies & Checklists

### Project Setup Checklist

- [ ] Create `CLAUDE.md` with tech stack, self-healing rules, validation checklist
- [ ] Create `docs/` folder with one file per hard problem
- [ ] Create `scripts/preflight.sh` for pre-build validation
- [ ] Create `.cursorrules` with project patterns
- [ ] Add `.env*` to .gitignore
- [ ] Set up Doppler/Infisical for secrets (not local .env files)

### Before Every Coding Session

- [ ] `git pull origin main`
- [ ] Verify correct branch
- [ ] Check environment variables are current

### Before Every Deployment

- [ ] `npm run build` locally — exits 0
- [ ] All TypeScript errors resolved
- [ ] Environment variables set on platform
- [ ] No secrets in code or git history

### Before Switching Computers

- [ ] `git add . && git commit -m "WIP" && git push`
- [ ] Or use the `done` alias

### Secret Management Rules

1. Use Doppler/Infisical for all secrets
2. Never commit .env files with real secrets
3. Separate configs per environment (dev/staging/prod)
4. Add `.env*` to .gitignore in every project
5. Rotate any exposed keys immediately

### Documentation Rules

1. Document every failure mode in CLAUDE.md as "if X → do Y"
2. Maintain one doc per hard problem in `docs/`
3. Include real error messages and their fixes
4. Update docs whenever debugging reveals new patterns
5. Keep validation checklist at bottom of CLAUDE.md

---

## Quick Reference: Self-Healing Rules Template

Copy this block into any project's CLAUDE.md:

```markdown
## Self-Healing Rules

- If npm run build has TypeScript errors → fix them and rebuild, don't skip
- If shadcn CLI fails → fallback to manual component files in src/components/ui/
- If API returns invalid_grant → mark needs_reauth flag, keep building other parts
- If database field/table missing → create it with defaults, don't crash
- If deployment stuck > 30 min → cancel and redeploy
- If environment variable missing → check .env, then platform dashboard, then ask human
- If CORS error → proxy through backend, never call external API from frontend
- If package not found → search npmjs.com for correct name before retrying
- If git push fails → check auth with `gh auth status`, fix before continuing
- If build works locally but fails deployed → check env vars match between local and platform
```

---

## Quick Reference: Validation Checklist Template

Copy this block into any project's CLAUDE.md:

```markdown
## Validation Checklist (must all pass before marking complete)

- [ ] `npm run build` exits with code 0
- [ ] `npm run lint` has no errors
- [ ] All pages render without console errors
- [ ] API health check returns 200: `curl -s https://YOUR-URL/api/health`
- [ ] Authentication flow completes end-to-end
- [ ] Environment variables verified on deployment platform
- [ ] No secrets committed to git: `git log --all -p | grep -i "secret\|password\|token" | head -20`
```

---

*Last updated: February 25, 2026*
*Source: Compiled from 50+ debugging sessions across ENT Agency projects*
