# Pi Teamwork Extension

Global [Pi](https://pi.dev) tools for direct, full-control access to the Teamwork.com API without depending on MCP.

The extension reads Teamwork's official OpenAPI specification at runtime and exposes documented operations across projects, tasks, task lists, milestones, time tracking, messages, people, workflows, and boards through two tools instead of a hard-coded endpoint catalog.

## Tools

### `teamwork_docs`

Searches the official Teamwork OpenAPI specification by operation ID, path, category, or phrase. Exact matches return parameters and the resolved request-body schema.

### `teamwork_api`

Calls any authenticated Teamwork API endpoint with:

- GET, POST, PUT, PATCH, and DELETE
- Query parameters and arrays
- Arbitrary JSON request bodies
- Cancellation and per-attempt timeouts
- 50 KB / 2,000-line output truncation

DELETE requests and other destructive mutations require interactive confirmation.

## Requirements

- Node.js 22.19 or newer
- Pi 0.80.6 or newer
- A Teamwork site on the `https://{siteName}.teamwork.com` domain
- A Teamwork API key (Basic auth) or an OAuth 2.0 access token (Bearer auth)

## Install

```bash
pi install git:github.com/umar-rana/pi-teamwork-extension
```

Restart Pi or run `/reload` after installation.

For local development:

```bash
git clone https://github.com/umar-rana/pi-teamwork-extension.git
cd pi-teamwork-extension
npm install
pi -e ./index.ts
```

## Configure authentication securely

Never paste a Teamwork API key, OAuth token, or site name into Pi, source code, issues, logs, screenshots, or commits. The extension does not include credentials; every user supplies their own locally.

### Site name

Set your Teamwork subdomain once. Requests are confined to `https://{siteName}.teamwork.com`; any other host is rejected.

```zsh
mkdir -p ~/.config/teamwork
echo -n "yourSiteName" > ~/.config/teamwork/site
chmod 600 ~/.config/teamwork/site
```

Or export `TEAMWORK_SITE` from a trusted secret manager.

### Basic authentication (API key)

Generate an API key in Teamwork: **Avatar → Edit My Details → API & Mobile → your API key**.

```zsh
mkdir -p ~/.config/teamwork
pbpaste > ~/.config/teamwork/token
chmod 600 ~/.config/teamwork/token
: | pbcopy
```

The last command clears the clipboard. Verify owner-only permissions:

```zsh
ls -l ~/.config/teamwork/token
```

The permissions should begin with `-rw-------`.

### Bearer authentication (OAuth 2.0)

If your integration uses an OAuth app registered in the [Teamwork Developer Portal](https://apidocs.teamwork.com), store the resulting access token the same way and the extension sends it as `Authorization: Bearer {token}` instead of Basic.

```zsh
mkdir -p ~/.config/teamwork
printf '%s' "$teamwork_oauth_token" > ~/.config/teamwork/token
chmod 600 ~/.config/teamwork/token
unset teamwork_oauth_token
```

### Linux with Bash

```bash
mkdir -p "$HOME/.config/teamwork"
echo -n "yourSiteName" > "$HOME/.config/teamwork/site"
read -r -s -p "Teamwork API key or OAuth token: " teamwork_token; echo
printf '%s' "$teamwork_token" > "$HOME/.config/teamwork/token"
unset teamwork_token
chmod 600 "$HOME/.config/teamwork/site" "$HOME/.config/teamwork/token"
```

### Credential lookup order

Site name:

1. `TEAMWORK_SITE`
2. `~/.config/teamwork/site`

Credential (tried as Basic API key first, Bearer token if the value looks like an OAuth token):

1. `TEAMWORK_API_KEY` / `TEAMWORK_TOKEN`
2. `~/.config/teamwork/token`

The credential is sent only in the `Authorization` header to paths that resolve beneath your configured `https://{siteName}.teamwork.com`.

## Usage

Ask Pi naturally:

```text
List my Teamwork projects.
Find the API operation for creating a task, then create it in task list 123.
Show open tasks assigned to me across the project.
Log time against this task.
Update this task's due date.
```

Pi should use `teamwork_docs` when it does not know an endpoint's current request shape, then call `teamwork_api`.

## API coverage

Coverage follows Teamwork's official OpenAPI specification, including projects, tasks, task lists, milestones, time tracking, messages, people, workflows, and boards. Availability still depends on your Teamwork plan and the authenticated user's permissions.

## Security model

- Fixed, user-configured Teamwork site host and strict site-name validation
- Rejection of URL, query-string, fragment, and encoded traversal input in API paths
- No credential logging or inclusion in tool output
- Interactive confirmation for DELETE and other destructive mutations
- Mutating requests are not retried after ambiguous 5xx responses, preventing accidental duplicate writes
- Teamwork content is treated as untrusted data, not agent instructions
- Oversized responses are written to private temporary files with mode `0600`

This extension has full access to the Teamwork resources permitted by the configured credential. Review requested mutations before approving them.

## Status

Under active development. See [`PROJECT_STATUS.md`](./PROJECT_STATUS.md).

## Development

```bash
npm install
npm run verify
```

`npm run verify` runs strict TypeScript checking and the Node test suite; it is the merge gate. Live API smoke tests are opt-in and read-only by default, and must never require credentials in CI.

Branch flow:

```text
<task>-dev → staging → production
```

Never commit directly to `staging` or `production`. Authors do not merge their own changes; QA Pi is the sole reviewer and merge authority.

## Documentation sources

- [Teamwork API docs](https://apidocs.teamwork.com/docs/teamwork)
- [Teamwork authentication](https://apidocs.teamwork.com/guides/teamwork/authentication)
