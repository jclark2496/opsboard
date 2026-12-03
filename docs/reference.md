# Opsboard reference

[Back to the README](../README.md)

Configuration, adapters, the heartbeat reporter and deployment, in full.

## Config

Start from the [example config](../switchboard.config.example.json) or add your first target in **Settings**. Save the result as `switchboard.config.json` in the repo root. That file is gitignored. Set `board.demo` to `false` to use your inventory in a build. The collector and build both validate the file against the [schema](../schema/switchboard.schema.json).

| Configure | Fields |
| --- | --- |
| Board identity | `board.name` for the page title and default footer, `board.wordmark` for the rail, `board.tagline` for the overview, `board.timezone` for timestamps. |
| Appearance and access | `theme.mode` accepts `system`, `light`, or `dark`. A saved browser preference takes precedence. Set `board.auth` to `gate` when an external sign-in gate protects the site. |
| Infrastructure and apps | `machines[]` records hosts, SSH users, locations, and checks. `apps[]` connects a site to its health URL, host, dependencies, and troubleshooting steps. |
| Deploys and agents | `repos[]` records repositories, branches, workflows, and token variable names. `agents[]` sets roles, `reportsTo`, heartbeat checks, and portraits (`robot-1` through `robot-6`). |
| Inventory and notes | `network.places[]` maps nodes by place. `devices.groups[]` holds device inventory. Use `runbooks`, `access`, `knowledge`, `backlog`, `followups`, `notices`, `recovery`, and `automations` for reference material. |

A check has an adapter, options, and an optional attention flag, for example `{ "adapter": "http", "attention": true, "options": { "maxAge": "2h" } }`. Set `attention: false` to omit that check from **Worth a look**.

**Save to file** validates and downloads the draft and saves a browser copy. The default localhost server also writes it to the repo. On a static host, move the download into your build environment yourself. For a guided setup, use the [fleet setup prompt](../SETUP_PROMPT.md).

## Adapters

| Adapter | Evidence it collects |
| --- | --- |
| `http` | GET the health URL. HTTP 200 is the default success code. Set `options.expect` for a different list of expected codes. The check distinguishes sign-in (401/403), redirects, timeouts, and failures. |
| `github-actions` | Read recent workflow runs, optionally filtered by branch and workflow in the check options, and report the latest matching release run. |
| `heartbeat` | Read a timestamped report from a file or URL. An explicit `ok: false` fails the check. A report older than `maxAge` is stale. |
| `ssh-uptime` | Read Linux `/proc/uptime` as the configured user. The collector pins the host key, removes its temporary key files after the check, and records a short error category. |
| `json` | Fetch an endpoint and compare a dotted path such as `$.a.b[0]` with `okValue`. An optional request header comes from an environment variable. |
| `static` | Display a configured state and label for a target with no live check. Its default expiry is 720 hours. |

The collector processes up to four targets at a time and writes `status/status.json`. A thrown check becomes `unknown` while collection continues. The available states are `ok`, `warn`, `fail`, `stale`, `unknown`, `auth`, `running`, and `redirect`. Each module implements `id`, `kinds`, `schema`, `env`, `check(target, options, ctx)`, and `demo()`. The CLI supplies a context with `fetch`, `env`, `now`, `timeoutMs`, and `readFile` for heartbeat files. The SSH adapter also accepts an injected `ctx.exec` for tests. [Adapter implementations](../adapters/) · [Collector](../src/collector/runner.mjs)

## Heartbeat reporter

On a reporting host, point the reporter at your private receiver and supply its token from the environment.

```bash
OPSBOARD_HEARTBEAT_URL=https://ops.example.com/api/heartbeat \
OPSBOARD_HEARTBEAT_ID=acme-vps-1 \
OPSBOARD_HEARTBEAT_TOKEN="$HEARTBEAT_TOKEN_ACME_VPS_1" \
node reporter/heartbeat.mjs
```

The reporter sends `id`, `observedAt`, `ok`, and `metrics` in a bearer-authenticated POST. The local dev server accepts `/api/heartbeat` and saves `heartbeats/<id>.json` when the token matches `HEARTBEAT_TOKEN_<ID>` (uppercase, hyphens replaced with underscores) or `OPSBOARD_HEARTBEAT_TOKEN`. GitHub Pages requires a separate receiver. [Shell reporter](../reporter/heartbeat.sh) · [PowerShell reporter](../reporter/heartbeat.ps1) · [systemd timer](../reporter/opsboard-heartbeat.timer)

The Settings **Test** button uses `/api/test` on localhost with the development server running. On static hosting it can probe a public HTTP endpoint that permits browser requests or check a public GitHub repository’s visibility. SSH checks and file-based heartbeats require a collector.

## Deploy on GitHub Pages

1. Enable GitHub Pages in your fork’s repository settings and choose **GitHub Actions** as the source.
2. To supply real inventory, set the optional `OPSBOARD_CONFIG` secret to the full config JSON. The workflow writes it into the build environment. The **built site includes the configuration and collected status**. Protect the site before using real inventory.
3. The job exposes `GITHUB_TOKEN` and `SSH_KNOWN_HOSTS` to the collector. Map any additional adapter variables, such as `SSH_KEY_*` and `HEARTBEAT_TOKEN_*`, from Actions secrets into the workflow’s `env` block.
4. Push to `main` or dispatch the workflow manually. It collects, builds, and deploys. It also refreshes on an hourly schedule at minute 17. Pull requests build and upload the artifact without deploying it. [Pages workflow](../.github/workflows/pages.yml)

### Any other static host

```bash
npm run collect
npm run build
```

Schedule these commands where the collector can reach your targets. Publish `dist/` after each build. It includes `status.json` and uses relative paths, so it also works under a project path such as `/opsboard/`. With the sample configuration the site stays in demo mode.
