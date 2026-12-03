<h1 id="opsboard">
  <picture>
    <source media="(max-width: 650px) and (prefers-color-scheme: dark)" srcset="docs/readme/cover-mobile-dark.jpg">
    <source media="(max-width: 650px)" srcset="docs/readme/cover-mobile-light.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/cover-dark.jpg">
    <img src="docs/readme/cover-light.jpg" alt="Opsboard: one dashboard that shows which of your sites are down and which releases failed, beside the sample Overview with machine cards and the Worth a look queue">
  </picture>
</h1>

**Opsboard is a dashboard for the machines and websites you run.** See which machines, sites, deployments, and agents need attention on one board.

Open an app to trace a failed check to its host, its dependencies, and the steps you recorded for fixing it. A separate collector gathers the readings and writes a status file, so the board itself is a static site that needs no SSH access or GitHub token to open.

| Stage | Runs on | Tested | License |
| --- | --- | --- | --- |
| Demo, with sample machines and sites | Node.js 18+, no package dependencies; GitHub Pages or any static host | 13 tests, plus scrub and redline checks in CI | MIT |

**[Try the live demo](https://jclark2496.github.io/opsboard/)** · [Run it locally](#quickstart) · [Configure your own board](docs/reference.md#config) · [Build note on forkthis](https://forkthis.ai/opsboard/)

<a id="features"></a>

## What it can do

### Find the next thing to check

- Start with **Worth a look**. It groups alerts by target and puts failures ahead of warnings, stale reports, and checks you explicitly flag for missing data. The overview also shows notices, dated follow-ups, and machine and app cards.
- Filter **Apps & sites** by name, failure, sign-in requirement, or health. Each app shows its website check, deploy result, host, dependencies, sign-in notes, and troubleshooting steps.
- Read the latest matching GitHub Actions run for a release branch and workflow. Queued and running releases have their own state. Pull-request runs are excluded from the release result.

### See how the fleet fits together

- Browse machines by location, check monitoring coverage, and see CPU, memory, and disk usage when a heartbeat supplies them. Keep dated recovery evidence and restore instructions with the inventory.
- Open a node on the configured network map, or use its table view. Group home devices by room or purpose and record their status in the config.
- Follow the agents’ reporting tree, inspect the latest heartbeat, and look up who owns each listed automation and when it runs.
- Press `/` to search machines, apps, repositories, agents, device groups, runbooks, and backlog items. Keep access instructions, knowledge links, and follow-ups alongside them.

### Connect and share the board

- Collect HTTP, GitHub Actions, heartbeat, SSH uptime, JSON endpoint, and static checks. Send host heartbeats from Node, shell, or PowerShell, with an optional five-minute systemd timer.
- Add machines, apps, repositories, and agents in **Settings**. Test connections, review changes, validate the draft, and copy or download the JSON. The local development server can also save it to disk.
- Serve the board as a static site with scheduled status updates. The responsive layout includes high-contrast light and dark themes. It follows your operating system until you choose a theme in the browser.

<a id="screenshots"></a>

## See it

![Opsboard’s demo Overview showing machine cards, app health, follow-ups, and the Worth a look queue](docs/screenshots/overview-demo.png)

Select a screenshot to open the full image.

| Settings | Empty board |
| --- | --- |
| [![Configuration editor](docs/screenshots/settings.png)](docs/screenshots/settings.png) | [![Overview before adding inventory](docs/screenshots/empty.png)](docs/screenshots/empty.png) |

| Agent reporting tree | Phone overview |
| --- | --- |
| [![Agent reporting relationships](docs/screenshots/agents.png)](docs/screenshots/agents.png) | [<img src="docs/screenshots/phone.png" alt="Overview on a phone" width="180">](docs/screenshots/phone.png) |

<a id="quick-start"></a>

## Quickstart

With Node.js 18 or newer and npm installed, run the following commands. The project has no package dependencies.

```bash
git clone https://github.com/jclark2496/opsboard.git
cd opsboard
npm run dev
```

Open [localhost:4173](http://localhost:4173). The **Your Ops** sample board opens with **Worth a look**, machine cards, and apps already populated. Open an app to see its website and deploy checks side by side. Turn off demo data from the Overview notice or in Settings to see the empty board in a fresh checkout.

<a id="project-details"></a>

### Checks in this repo

```bash
npm test
npm run build
npm run scrub
npm run redlines
```

The tests cover validation, adapters, freshness, attention ordering, rendering, and scrubbing. The scrub check scans the working tree and Git history. The redline check scans the built site. [CI workflow](.github/workflows/ci.yml)

<a id="adapters"></a>
<a id="security"></a>

## How it’s built

- **Collector.** `npm run collect` processes up to four targets at a time and writes `status/status.json`. A thrown check becomes `unknown` while collection continues. [Collector](src/collector/runner.mjs)
- **Adapters.** One module per kind of evidence: `http` (a health URL and its status code), `github-actions` (the latest matching release run), `heartbeat` (a timestamped report from a file or URL), `ssh-uptime` (Linux `/proc/uptime` with a pinned host key), `json` (a dotted path compared with `okValue`), and `static` (a configured state with no live check). The [reference](docs/reference.md#adapters) lists what each collects and the module interface. [Adapter implementations](adapters/)
- **Freshness.** Each observation carries a timestamp and expiry, and the board works out ok, warn, fail, stale, unknown, auth, running, or redirect from it. [Status and freshness logic](src/web/js/model.js)
- **Build.** `npm run build` writes a static site to `dist/` with relative paths, so it works under a project path such as `/opsboard/`. The [Pages workflow](.github/workflows/pages.yml) collects, builds, and deploys on push and every hour.
- **Heartbeat reporters.** Node, shell, and PowerShell reporters send a bearer-authenticated POST with `id`, `observedAt`, `ok`, and `metrics`. [Reporters](reporter/)
- **Secrets stay in the collector environment.** The config only names variables such as `tokenEnv`, `keyEnv`, `knownHostsEnv`, and `headerEnv`. The Settings preview shows variable names and masks string values in fields named for secrets, such as `password` or `token`. Validation rejects common secret fields and token formats. Use a token with workflow run read access scoped to the intended repositories. Keep private keys, tokens, and SSH files out of the repository.

## One design decision

**Checks run in a collector, and the board reads the results.** Opening the static dashboard does not require SSH access or a GitHub token. Each observation carries a timestamp and expiry. When the collector stops reporting, an old success becomes stale, a missing reading shows as unknown, and a recorded failure stays visible.

<a id="config"></a>
<a id="deploy-on-github-pages"></a>

## Make it yours

- **Your inventory.** Start from the [example config](switchboard.config.example.json) or add your first target in **Settings**, and save the result as `switchboard.config.json` in the repo root (it is gitignored). Set `board.demo` to `false` to use your inventory in a build. The collector and build both validate it against the [schema](schema/switchboard.schema.json). Every field is in the [config reference](docs/reference.md#config).
- **A guided setup.** The [fleet setup prompt](SETUP_PROMPT.md) walks an assistant through building the config with you.
- **Heartbeats from your hosts.** Point the reporter at a private receiver with its token in the environment. See [Heartbeat reporter](docs/reference.md#heartbeat-reporter).
- **Hosting.** Enable GitHub Pages with **GitHub Actions** as the source and, for real inventory, set the `OPSBOARD_CONFIG` secret. Or run `npm run collect` and `npm run build` on a schedule and publish `dist/`. Both are in [Deploy on GitHub Pages](docs/reference.md#deploy-on-github-pages).

<a id="later"></a>

## Known limits

- **The published board shows everything in it.** Treat every field as visible to its readers, including hostnames, runbooks, and URLs; a Pages build includes the configuration and collected status. Put a real inventory behind your host’s access controls, Cloudflare Access, or oauth2-proxy. The `board.auth` setting documents an existing gate, and Overview warns when a populated board has it set to `none`.
- **Private checks need a private collector.** Keep SSH checks, private admin URLs, and heartbeat receivers on a private network such as Tailscale or WireGuard. A hosted runner needs its own network access. GitHub Pages cannot receive heartbeats or write the config back.
- **One board, sign-in delegated to the host.** Alerting, built-in accounts, Docker packaging, a first-run wizard, an adapter marketplace, an accent picker, a visual map editor, translations, and server-side config writes on static hosts are outside this version.

## Credits and license

[MIT License](LICENSE).

---

<p><img src="docs/readme/fork.svg" width="18" height="18" alt=""> <b>Part of <a href="https://forkthis.ai/">forkthis</a></b> · projects and proofs of concept · <a href="https://forkthis.ai/opsboard/">Opsboard’s build note</a></p>
