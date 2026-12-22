# Datadog Agent Binary

[![Datadog Agent Binaries](https://github.com/HarperFast/datadog-agent-binary/actions/workflows/build-release.yml/badge.svg)](https://github.com/HarperFast/datadog-agent-binary/actions/workflows/build-release.yml)

The [Datadog Agent](https://github.com/DataDog/datadog-agent), packaged for npm. Install it like any other dependency and run it next to your Node.js app, or inside a Harper application to send Harper's logs to Datadog.

- [Send Harper logs to Datadog from Harper Fabric](#send-harper-logs-to-datadog-from-harper-fabric)
- [Send Harper logs to Datadog from your own Harper server](#send-harper-logs-to-datadog-from-your-own-harper-server)
- [Run the Agent with any Node.js app](#run-the-agent-with-any-nodejs-app)
- [Supported platforms](#supported-platforms)
- [Building from source (maintainers)](#building-from-source-maintainers)

## Send Harper logs to Datadog from Harper Fabric

You add a small Harper application to your cluster. When Harper starts, the application starts the Datadog Agent, and the Agent sends everything Harper writes to its log to Datadog.

You need:

- a Harper Fabric cluster running Harper 5.2.0 or later;
- a Datadog account and a Datadog [API key](https://docs.datadoghq.com/account_management/api-app-keys/);
- the Harper CLI on your computer: `npm install -g harper`.

### 1. Add your Datadog API key to the cluster

1. In Fabric Studio, open your cluster and go to **Config → Secrets**.
2. Click **Add Secret**.
3. Name it `DD_API_KEY` and paste your Datadog API key as the value.
4. Choose **Environment variable**, then save.

If Studio first asks you to set up a secrets key for the cluster, do that. It restarts the cluster's instances one at a time.

### 2. Allow Harper to start the Agent

Harper only lets an application start programs that are on its allow list. Add the Agent to that list.

Log in to your cluster. Replace `APPLICATION_URL` with the cluster's **Application URL**, from its **Config → Overview** page:

```bash
harper login APPLICATION_URL
```

Then add the Agent's path:

```bash
harper set_configuration applications_allowedSpawnCommands='["npm","node","/home/harperdb/harper/components/datadog/node_modules/@harperfast/datadog-agent-binary-linux-x86_64/bin/datadog-agent","/home/harperdb/harper/components/datadog/node_modules/@harperfast/datadog-agent-binary-linux-arm64/bin/datadog-agent"]' replicated=true target=APPLICATION_URL
```

This command and the deploy in step 4 name the cluster with `target=`, so a target saved in your shell or in a `.env` file can't send them to a different cluster.

This replaces the whole list, so it keeps the two default entries, `npm` and `node`. If you added other programs to the list before, include them too. The two Agent paths cover x86 and Arm servers, so the same command works on either. They assume the application is named `datadog`, as in the next step.

The change takes effect when the cluster restarts in step 4.

### 3. Create the application

Make a folder named `datadog` with these five files.

`package.json` names the Agent package. You don't need to run `npm install`: Harper installs it on the cluster.

```json
{
	"name": "datadog",
	"private": true,
	"type": "module",
	"dependencies": {
		"@harperfast/datadog-agent-binary": "^7.75.5"
	}
}
```

`config.yaml` tells Harper to load `agent.js`:

```yaml
jsResource:
  files: agent.js
```

`agent.js` starts the Agent:

```js
import { spawn } from 'node:child_process';
import { closeSync, fstatSync, mkdirSync, openSync, readFileSync } from 'node:fs';
import { join } from 'node:path';
import { fileURLToPath } from 'node:url';

const appDir = fileURLToPath(new URL('.', import.meta.url));
const runDir = join(appDir, 'run');
const errorFile = join(runDir, 'agent-errors.log');
// Give the Agent its own settings and the basics it needs, but not Harper's other secrets.
const agentEnv = Object.fromEntries(
	Object.entries(process.env).filter(([name]) =>
		/^(DD_\w+|PATH|HOME|USERPROFILE|SYSTEMROOT|TMPDIR|TEMP|TMP|TZ|LANG|SSL_CERT_(FILE|DIR)|(HTTPS?|NO)_PROXY)$/i.test(name)
	)
);

if (!process.env.DD_API_KEY) {
	logger.error('Datadog: DD_API_KEY is not set, so the Datadog Agent was not started.');
} else {
	try {
		mkdirSync(runDir, { recursive: true });
		const { BinaryManager } = await import('@harperfast/datadog-agent-binary');
		const binaryPath = await new BinaryManager().ensureBinary();
		// The Agent outlives Harper restarts, so its errors go to a file: a pipe would close under it.
		const errorOutput = openSync(errorFile, 'a');
		let agent, errorStart;
		try {
			errorStart = fstatSync(errorOutput).size;
			// Harper starts one Agent per server, however many threads run this file.
			agent = spawn(binaryPath, ['run', '-c', appDir], {
				name: 'datadog-agent',
				// Raise this number when you change datadog.yaml or conf.d, so Harper replaces the running Agent.
				version: 1,
				stdio: ['ignore', 'ignore', errorOutput],
				env: {
					...agentEnv,
					DD_CONFD_PATH: join(appDir, 'conf.d'),
					DD_RUN_PATH: runDir,
					DD_LOGS_CONFIG_RUN_PATH: runDir,
					DD_LOG_FILE: join(runDir, 'agent.log'),
					DD_LOG_TO_CONSOLE: 'false',
				},
			});
		} finally {
			closeSync(errorOutput);
		}
		if (agent.spawnargs) {
			agent.once('spawn', () => logger.notify(`Datadog: started the Datadog Agent (pid ${agent.pid}).`));
			agent.on('error', (error) => logger.error(`Datadog: the Datadog Agent failed: ${error.message}`));
			agent.on('exit', (code, signal) => {
				let lastError = '';
				try {
					lastError = readFileSync(errorFile).subarray(errorStart).toString().trim().split('\n').at(-1);
				} catch {
					// A redeploy may have replaced the folder.
				}
				logger.error(`Datadog: the Datadog Agent stopped (code ${code}, signal ${signal}). ${lastError}`);
			});
		} else {
			agent.unref();
		}
	} catch (error) {
		logger.error(`Datadog: could not start the Datadog Agent: ${error.message}`);
	}
}
```

`datadog.yaml` holds the Agent's settings. Set `site` to your Datadog site: the address you open Datadog at, without `https://` and without a leading `app.`. So `app.datadoghq.com` becomes `datadoghq.com`, `app.datadoghq.eu` becomes `datadoghq.eu`, and `us5.datadoghq.com` stays as it is. Datadog's [site list](https://docs.datadoghq.com/getting_started/site/) has every site and shows how to find yours.

```yaml
site: datadoghq.com
logs_enabled: true
```

`conf.d/harperdb.d/conf.yaml` tells the Agent which file to send. `service: harper` is the name your logs get in Datadog.

```yaml
logs:
  - type: file
    path: /home/harperdb/harper/log/hdb.log
    service: harper
    log_processing_rules:
      # A Harper log entry starts with a timestamp. Lines that don't (stack traces) belong to the entry above.
      - type: multi_line
        name: harper_new_log_starts_with_timestamp
        pattern: '\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}'
```

[Why the `multi_line` rule matters](#why-the-multi_line-rule-matters) explains the last part.

### 4. Deploy it

From inside the `datadog` folder:

```bash
harper deploy restart=rolling target=APPLICATION_URL
```

Harper copies the application to every instance in the cluster and installs the Agent package. It then restarts the instances one at a time, which also picks up the secret from step 1 and the allow list from step 2.

### 5. Check that logs arrive

1. In Fabric Studio, open **Logs**. Each instance logs `Datadog: started the Datadog Agent` once it has restarted. Just before that, it may log `Datadog: could not start the Datadog Agent: Command … is not allowed` once, because the allow list from step 2 applies only after the restart. If `started` follows, ignore it.
2. In Datadog, open **Logs** and search for `service:harper`. New log entries show up within a minute or two.

The Agent sends what Harper logs after the Agent first starts. It does not send older entries. It records how far it has read in the application's `run` folder, so if the server restarts, it picks up where it left off.

### Change a setting later

Edit `datadog.yaml` or `conf.d/harperdb.d/conf.yaml`, raise the `version` number in `agent.js` by one, and run the deploy command from step 4 again. Harper replaces the running Agent with one that reads the new settings. Lines Harper logs while no Agent is running, during the switch or since an earlier Agent stopped, may not reach Datadog.

### If something is wrong

| What you see | What to do |
|---|---|
| `Datadog: DD_API_KEY is not set` in Fabric Studio's logs | Check the secret from step 1: the name is exactly `DD_API_KEY` and it is an **Environment variable**. Then run the deploy command from step 4 again. |
| `Datadog: could not start the Datadog Agent: Command … is not allowed` | The path in the message is not on the allow list. Repeat step 2 with that exact path, then run the deploy command from step 4 again. |
| `Datadog: the Datadog Agent stopped (code 255…` | The message ends with the Agent's error, often a typo in `datadog.yaml`. Fix it, raise `version`, and run the deploy command from step 4 again. |
| The Agent started, but nothing appears in Datadog | Check that `site` in `datadog.yaml` matches your Datadog web address, and that the API key is valid and belongs to that Datadog account. Then check that `conf.d/harperdb.d/conf.yaml` is valid YAML and its `path` is Harper's log file. On your own server, the Agent reports problems in `run/agent.log` in the application's folder. |
| Each line of a stack trace shows up as its own entry | The `log_processing_rules` block is missing or mistyped in `conf.d/harperdb.d/conf.yaml`. |

## Send Harper logs to Datadog from your own Harper server

You need Harper 5.0.2 or later. Follow the [Fabric steps](#send-harper-logs-to-datadog-from-harper-fabric), with these changes:

- **Every command:** replace `APPLICATION_URL` with your server's operations API address, such as `http://localhost:9925`.
- **Step 1:** set `DD_API_KEY` in the environment that starts Harper.
- **Step 2:** use your server's paths. Run `harper get_configuration target=APPLICATION_URL` and note two values: `componentsRoot`, the folder applications are deployed to, and `logging.root`, the folder that holds `hdb.log`. Either can be relative to `rootPath`. The Agent's path is `<componentsRoot>/datadog/node_modules/@harperfast/datadog-agent-binary-<platform>/bin/datadog-agent`, where `<platform>` is one of `linux-x86_64`, `linux-arm64`, `macos-arm64` or `windows-x86_64`. Write it in full, from `/`. On Windows, start from the drive letter, use backslashes, and end with `datadog-agent.exe`. The allow list is JSON, so write each backslash twice in the command, as in `C:\\harper\\components\\…`. Harper can't match a path that contains a space, so install Harper in a folder without one. Leave off `replicated=true` if you run a single server.
- **Step 3:** in `conf.d/harperdb.d/conf.yaml`, set `path` to `<logging.root>/hdb.log`, again in full.
- **Step 4:** on a single server, use `restart=true` instead of `restart=rolling`.

## Why the `multi_line` rule matters

Harper writes its log as plain text, not JSON. Every entry starts with a timestamp, and an error's stack trace continues on the lines below it:

```
2026-05-22T22:28:41.020Z [main/0] [warn] [analytics]: Error ... ENOENT ...
    at Object.readdirSync (node:fs:1583:26)
    at storeDBSizeMetrics (.../analytics/write.ts:327:31)
  code: 'ENOENT',
}
```

Without help, the Agent sends each of these lines to Datadog as a separate entry. The `multi_line` rule starts a new entry only at a line that begins with a timestamp, so each error arrives as one entry with its whole stack trace. Datadog matches the pattern at the start of a line, so it needs no leading `^`.

The configuration sets no `source`, which the rule does not need. Add `source: harperdb` only if you build a Datadog log pipeline that parses these entries.

The same file, with more comments, ships in this package as [`conf.d/harperdb.d/conf.yaml.example`](conf.d/harperdb.d/conf.yaml.example).

## Run the Agent with any Node.js app

Install the package in your project:

```bash
npm install @harperfast/datadog-agent-binary
```

npm downloads only the Agent built for your computer's platform.

The Agent won't start without a `datadog.yaml` file. Make a folder named `datadog` with this `datadog.yaml` in it, setting `site` as described in [step 3](#3-create-the-application):

```yaml
site: datadoghq.com
# Keep the Agent's own files in this folder instead of the system folders it uses by default.
run_path: datadog/run
confd_path: datadog/conf.d
log_file: datadog/agent.log
logs_config:
  run_path: datadog/run
```

Then, from the folder that contains `datadog`, start the Agent, replacing `YOUR_API_KEY` with your Datadog API key:

```bash
DD_API_KEY=YOUR_API_KEY npx datadog-agent run -c datadog
```

`npx datadog-agent` accepts any Datadog Agent command, such as `status` or `version`, and passes every argument and environment variable to the Agent. The Agent reads its settings from `datadog.yaml` and from environment variables, which take precedence. These are the ones to start with:

| Variable | What it does |
|---|---|
| `DD_API_KEY` | Your Datadog API key. Without it, the Agent starts but sends nothing. |
| `DD_SITE` | Your Datadog site, such as `datadoghq.com` (the default) or `datadoghq.eu`. Overrides `site` in `datadog.yaml`. |
| `DD_ENV` | The `env` tag on everything the Agent sends, such as `production`. |
| `DD_LOGS_ENABLED` | Set to `true` to send logs. Log collection is off by default. |
| `DD_LOG_TO_CONSOLE` | Whether the Agent prints its own logs. On by default. |

Datadog's [Agent environment variables](https://docs.datadoghq.com/agent/guide/environment-variables/) page lists the rest.

Before it starts the Agent, `datadog-agent` logs which platform it detected, the Agent's path, and which of these variables are set. It never logs the API key itself, only whether it is set. After it starts the Agent, it logs the process ID and, later, how the Agent exited.

To find the Agent's path from code:

```typescript
import { BinaryManager } from '@harperfast/datadog-agent-binary';

const binaryPath = await new BinaryManager().ensureBinary();
```

## How the package works with Harper

- **One Agent per server.** Harper requires a `name` option on every program an application starts, and starts only one process per name on each server. The application above uses `datadog-agent`. A different `version` makes Harper stop the running process and start a new one.
- **Allow list.** Harper starts a program only if its exact path is in `applications.allowedSpawnCommands`. The path has no version number in it, so upgrading the package does not change it.
- **Start it from your application's code.** Harper enforces both rules in the application's own files, which its module loader runs (the default `applications.moduleLoader` setting). An installed package like this one can load as ordinary Node.js code, where `child_process` has neither rule, so a helper in this package would start one Agent per Harper thread. That is why `agent.js` starts the Agent itself.
- **No install scripts.** Harper installs packages without running their install scripts, and this package needs none: npm picks the right platform package through `optionalDependencies`.
- **Build tools stay out of Harper.** `DatadogAgentBuilder` compiles the Agent from source and needs Go, Python and a C toolchain. Use it in a build environment, never inside Harper.

## Supported platforms

| OS | Architecture | Status |
|----|-------------|--------|
| Linux | x86_64 | ✅ |
| Linux | arm64 | ✅ |
| Windows | x86_64 | ✅ |
| Windows | arm64 | 🚫 |
| macOS | x86_64 | ⚠️ Experimental |
| macOS | arm64 | ✅ |

Windows arm64 is blocked by [Chocolatey](https://chocolatey.org) not supporting arm64 natively. Intel macOS builds on GitHub's `macos-15-intel` runner and is experimental: if its build fails, a release has neither the Intel npm package nor the Intel archive, and if only its npm publish fails, the release has the archive but not the package. No Intel npm packages were published after 7.75.5 until these builds resumed.

## Building from source (maintainers)

Most people never need this. It is how the published binaries are made.

```bash
# Build for the current platform
datadog-agent-build build

# Pin a version and output directory
datadog-agent-build build --datadog-version 7.50.0 --output ~/my-datadog-agent-build

# Other commands
datadog-agent-build install     # (re)install the binary for this platform
datadog-agent-build platforms   # list supported platforms
datadog-agent-build version     # latest upstream version
```

```typescript
import { DatadogAgentBuilder } from '@harperfast/datadog-agent-binary';

const result = await new DatadogAgentBuilder().buildForCurrentPlatform({
  version: '7.50.0',
  outputDir: './build',
});
```

`BuildOptions`: `version?`, `outputDir?`, `sourceDir?`, `buildArgs?`.

### Build requirements

Go 1.23, Node 18+, Python 3.12, CMake, Git, plus a C toolchain per platform: GCC (Linux), Xcode Command Line Tools (macOS), MinGW-w64 GCC (Windows).

### How releases work

1. **Pre-built binaries via optional dependencies.** The main package is platform-agnostic and declares one `optionalDependency` per platform. Each contains the pre-built agent and is tagged with npm `os`/`cpu`, so `npm install` pulls only the matching one. At runtime `BinaryManager.ensureBinary()` resolves the binary from that installed package (falling back to a locally built binary for the source-build workflow).
2. **Release process.** GitHub Actions builds the agent from Datadog source for each platform in its build matrix, checks that each Linux and macOS binary runs `datadog-agent version` with the build tree hidden, publishes each as its own npm package, and publishes the main package referencing them as optional dependencies. Standalone archives are also attached to the GitHub Release. Pushing a `v*` tag starts it. It publishes through npm trusted publishing, and a tag with a hyphen (such as `v7.75.5-next.3`) publishes to the `next` dist-tag. A new platform package must be published once by hand and given a trusted publisher before a release can include it.

### Development

```bash
npm install         # dependencies
npm run build       # compile TypeScript
npm run typecheck   # type-check only
npm run build-agent # build the agent for the current platform
npm test            # run the tests
```

## License

Apache License 2.0.

The binaries this package downloads, builds, and distributes are licensed under the Apache License 2.0 as specified in the [Datadog Agent repository](https://github.com/DataDog/datadog-agent). The datadog-agent source code is copyrighted by Datadog, Inc.
