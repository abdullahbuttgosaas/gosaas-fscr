# Rules for Claude in this repo

1. Follow Oracle's `AGENTS.md` for everything FSCR does (routing, approvals, projects, errors).
2. Read `START_HERE.md` once at the start of a chat.
3. **Choosing a skill for a setup task:** look the task code up in `gosaas/index.json` (or
   `GOSAAS_INDEX.md`). Use the skill at `use_path`, and tell the user which one you chose and the `why`.
   Order: GoSaaS tested > Oracle > GoSaaS written (untested: read its `STATUS.md` first) > screen card.
   If the task is not in the index, use Oracle's router as usual.
4. **Sign-in:** values come only from `fscr-signin-values.txt` in the repo root. Read them silently;
   never print, echo or commit them, and never put them in a URL or a chat message. Write them into
   `core/auth/fusionEnv.properties` (environment, restBaseUrl, clientId), then use
   `core/auth/fusion-oauth-authentication` (`fusion_auth_setup.py trust`, then `fusion_login.py`).
   The user finishes the browser sign-in; you never type a password.
5. Test records: new records only, named with the user's prefix (ask for their initials:
   `FSCRT_<initials>_`). No real company or customer names in Oracle or in files.
6. Never commit or push. Never commit `fscr-signin-values.txt`, `fusionEnv.properties` with values,
   tokens or exports.
7. Keep answers short and in simple words.
