# Authentication Patterns

Sign-in flows and session persistence for cmux browser surfaces, within the Limits in [SKILL.md](../SKILL.md): sign in only to a system Timothy names in the prompt, and never type a credential yourself. Timothy signs in in the webview.

**Related**: [session-management.md](session-management.md), [SKILL.md](../SKILL.md)

## Contents

- [Sign-In Flow](#sign-in-flow)
- [Saving Authentication State](#saving-authentication-state)
- [Restoring Authentication](#restoring-authentication)
- [OAuth, SSO and Two-Factor Flows](#oauth-sso-and-two-factor-flows)
- [Expired Sessions](#expired-sessions)
- [Security Practices](#security-practices)

## Sign-In Flow

```bash
cmux browser open https://app.example.com/login --json
cmux browser surface:7 wait --load-state complete --timeout-ms 15000

# Stop here and ask Timothy to sign in in the webview.
# Don't fill the username, password or code fields from 1Password,
# an environment variable such as $APP_PASSWORD, or anywhere else.

# When Timothy says it's done:
cmux browser surface:7 wait --url-contains "/dashboard" --timeout-ms 20000
cmux browser surface:7 snapshot --interactive
```

## Saving Authentication State

After Timothy signs in, you can save state for reuse. Write it under `$TMPDIR`, never into a repo checkout or the current directory:

```bash
cmux browser surface:7 state save "$TMPDIR/cmux-auth-state.json"
```

State includes cookies, localStorage, sessionStorage, and open tab metadata for that surface.

## Restoring Authentication

```bash
cmux browser open https://app.example.com --json
cmux browser surface:8 state load "$TMPDIR/cmux-auth-state.json"
cmux browser surface:8 goto https://app.example.com/dashboard
cmux browser surface:8 snapshot --interactive
```

## OAuth, SSO and Two-Factor Flows

Same rule: open the start page, then ask Timothy to finish the provider sign-in and any second factor in the webview.

```bash
cmux browser open https://app.example.com/auth/google --json
# Ask Timothy to complete the sign-in, then:
cmux browser surface:7 wait --url-contains "app.example.com" --timeout-ms 120000
cmux browser surface:7 state save "$TMPDIR/cmux-oauth-state.json"
```

Don't set session cookies or tokens yourself with `cookies set`.

## Expired Sessions

```bash
#!/usr/bin/env bash
set -euo pipefail

STATE_FILE="$TMPDIR/cmux-auth-state.json"
SURFACE="surface:7"

if [ -f "$STATE_FILE" ]; then
  cmux browser "$SURFACE" state load "$STATE_FILE"
fi

cmux browser "$SURFACE" goto https://app.example.com/dashboard
URL=$(cmux browser "$SURFACE" get url)

if printf '%s' "$URL" | grep -q '/login'; then
  echo "Session expired: ask Timothy to sign in in the webview, then save state again."
fi
```

## Security Practices

1. Never write state files into a repo checkout or the current directory; they include auth tokens.
2. Never type a credential. Timothy signs in in the webview.
3. Clear state and cookies after sensitive tasks:

```bash
cmux browser surface:7 cookies clear
rm -f "$TMPDIR/cmux-auth-state.json"
```
