# Sentry

Gives every Garply session Sentry's command-line tool (`sentry`, formerly `sentry-cli`), set up for
your Sentry organisation.

- **Works with:** sentry.io and self-hosted Sentry.
- **Runs on:** Garply Desktop and the hosted service.
- **You set:** your organisation's slug; optionally a default project and the address of a
  self-hosted Sentry (it defaults to `https://sentry.io/`).
- **Credential:** a Sentry auth token (kind `token`), which you give Garply once. It is never
  written to a file: `sentry` and `sentry-cli` are wrapped so that each run gets it as `SENTRY_AUTH_TOKEN`.
  Give the token only the scopes the sessions need (`org:read`, `project:read` and `event:read`
  to look at issues; add `project:releases` to manage releases).
- **Writes:** nothing in your home. It sets `SENTRY_ORG` and `SENTRY_URL` in the session's
  environment and adds wrappers for `sentry` and `sentry-cli`.
- **Talks to:** the Sentry address you set, and nothing else.
- **Does not:** install the command, which Garply's session image does not include. Where it is
  missing, the extension's notes tell the agent to run `npm install -g @sentry/cli` (it installs
  `sentry` and `sentry-cli` into the session's `~/.local/bin`, without root, and the wrappers find
  them there). To have it in every session, add it to your Garply environment.
