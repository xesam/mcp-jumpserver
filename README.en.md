# mcp-jumpserver

English | [简体中文](README.md)

A Model Context Protocol (MCP) server that gives AI agents persistent shell sessions to servers accessed through JumpServer. It uses an interactive SSH connection and keeps the session open across commands, so shell state such as the working directory and environment variables is preserved.

All remote access goes through JumpServer, including its authentication, authorization, and audit controls.

## 1. Features

- Connects to JumpServer / KoKo using OpenSSH and a PTY; the login interaction is driven by the agent on the MCP client side
- Persistent shell sessions with explicit `connect`, `send_input`, `confirm_shell`, `execute`, and `close` operations
- Session reuse by MCP client and asset, including sessions whose login has not finished yet
- Serialized commands within a session and parallel operation across sessions
- Explicit handling for interactive, busy, timed-out, cancelled, and disconnected sessions
- Checks that the asset name declared in `connect` is in the allowlist, and checks session ownership
- Structured logs written to stderr, leaving the stdio MCP transport available for protocol messages; input text and terminal text are never logged

## 2. Requirements

- Node.js 20 or later
- OpenSSH client
- `node-pty` ships prebuilt binaries for mainstream platforms, so local compilation is normally unnecessary; the build toolchain is only needed when no prebuilt binary matches the platform (Xcode Command Line Tools on macOS, Visual Studio C++ build tools on Windows, or python3 with make and g++ on Linux)
- Access to a JumpServer SSH endpoint and authorization for the target assets
- SSH key authentication, with the key specified in `~/.ssh/config` or by `jumpserver.auth.key_path` in the configuration file

### 2.1 Limitations

- The target host's shell must be POSIX-compatible (`execute` relies on `eval`, `printf`, and `$?`); non-POSIX shells (fish, csh) and network device CLIs are not supported.
- The allowlist constrains only the asset name passed to `connect` (which is also the session-reuse key), not the host the agent actually logs into: every host reachable by the bastion account is reachable. The host the agent actually logs into can only be checked against the `hostname` and `prompt_line` returned by `confirm_shell`, with an optional `warning` field when they look inconsistent. The warning is informational, not an enforced check. Access control must be enforced in JumpServer.
- While a session is `interactive`, `send_input` writes arbitrary text to the terminal. Once the agent has reached any host's shell, it can run commands through `send_input` without calling `confirm_shell`; in that case there is no host-mismatch `warning`, and client-side approval configured only for `execute` does not apply.
- `close` sends `exit` in a confirmed shell and then terminates the local `ssh` process to disconnect from the bastion host; it does not send an exit command to the JumpServer menu.

## 3. Installation

The package is published to npm; an MCP client starts it with `npx`, with no install or build required:

```bash
npx -y mcp-jumpserver
```

This command starts the stdio MCP server directly and is normally not run by hand — see "5. MCP Client Setup" for how to register it in a client. On first run npm downloads the package (`node-pty` ships prebuilt binaries for mainstream platforms, so local compilation is normally unnecessary). You can also install globally and then use the `mcp-jumpserver` command:

```bash
npm install -g mcp-jumpserver
```

Build from source (for developing this server, or to set it up from a local source build):

```bash
git clone https://github.com/xesam/mcp-jumpserver.git
cd mcp-jumpserver
npm install
npm run build
```

The build output is in `dist/`, with `dist/index.js` as the entry point.

### 3.1 Troubleshooting

The error codes returned by a failed `connect` carry direct clues for two environment problems:

- `ssh_not_found`: no `ssh` executable was found in the `PATH` of the MCP server process. The error message includes the current `PATH`. Install the OpenSSH client, or fix `PATH` in the environment that launches the MCP client.
- `pty_spawn_failed`: node-pty could not spawn the `ssh` process. On macOS the most common cause is node-pty's `spawn-helper` binary missing the executable bit (the error resembles `posix_spawn failed: Permission denied`). Since 0.0.2 a postinstall script restores the bit automatically; in environments that disable lifecycle scripts, run `chmod +x <spawn-helper path>` manually using the path from the error message.

## 4. `mcp-jumpserver.yaml` Configuration

This chapter covers only the server's own configuration file. For how to register the server in Claude Code, Codex, and OpenCode, see "5. MCP Client Setup".

### 4.1 Getting the example file

Copy the example configuration and edit it for your environment. See [`mcp-jumpserver.example.yaml`](mcp-jumpserver.example.yaml) for all fields and defaults; the file ships with the npm package and is also available in [the repository](https://github.com/xesam/mcp-jumpserver/blob/main/mcp-jumpserver.example.yaml):

```bash
# Without a local clone, download from GitHub
curl -o mcp-jumpserver.yaml https://raw.githubusercontent.com/xesam/mcp-jumpserver/main/mcp-jumpserver.example.yaml

# With a clone of the repository, or a local install of the package, copy the file
cp mcp-jumpserver.example.yaml mcp-jumpserver.yaml
cp node_modules/mcp-jumpserver/mcp-jumpserver.example.yaml mcp-jumpserver.yaml
```

### 4.2 Configuration file path

The configuration file path is taken from the `MCP_JUMPSERVER_CONFIG` environment variable. If it is not set, the server reads `mcp-jumpserver.yaml` from the process working directory. This file holds real environment details, and the repository's `.gitignore` does not exclude it, so take care not to commit it.

When registering the server in a client, write `MCP_JUMPSERVER_CONFIG` as an absolute path: `~` is not expanded, and a relative path is resolved against the working directory of the MCP server process, which changes with the directory the client is started from.

### 4.3 JumpServer connection parameters

There are two ways to specify the JumpServer connection; provide at least one:

```yaml
# Option 1: a Host alias from ~/.ssh/config; host, port, user, and key come from the SSH configuration
jumpserver:
  sshTarget: jumpserver
  auth:
    method: ssh_key
```

```yaml
# Option 2: explicit connection parameters
jumpserver:
  host: jumpserver.example.com
  port: 2222                 # default 22
  username: your-name
  auth:
    method: ssh_key
    key_path: ~/.ssh/id_ed25519
```

When `sshTarget` is set, `host`, `port`, `username`, and `auth.key_path` are ignored.

### 4.4 Other fields

| Field | Default | Description |
|---|---|---|
| `assets.allowed` | required | Asset names that may be connected to; the `asset` argument of `connect` must match one of them exactly |
| `ssh.connect_timeout` | 30 | SSH connection timeout in seconds |
| `ssh.keepalive_interval` | 30 | SSH keepalive interval in seconds |
| `session.idle_timeout` | 600 | Local idle-session cleanup limit in seconds |
| `session.max_sessions` | 3 | Maximum number of concurrent sessions |
| `session.command_timeout` | 60 | Default command timeout in seconds; can be overridden per `execute` call |
| `session.output_limit` | 65536 | Maximum command output in bytes, up to 1 MiB; can be overridden per `execute` call |
| `expect.menu_timeout` | 30 | Time limit in seconds for `connect` to wait for the first screen of output |
| `expect.shell_timeout` | 30 | Time limit in seconds for `confirm_shell` to wait for its probe marker |
| `expect.close_timeout` | 10 | Time limit in seconds for `cancel` to wait for its probe marker and for `close` to wait for the target shell to exit |
| `expect.quiet_period_ms` | 1000 | Quiet period in milliseconds used to decide that terminal output has stopped |
| `expect.input_timeout` | 10 | Default time limit in seconds for `send_input` to wait for output to stop; can be overridden per call |

`session.idle_timeout` only controls local cleanup; the server does not detect the server-side idle timeout. Set it according to the shortest server-side idle timeout in your environment.

## 5. MCP Client Setup

This chapter gives the project-scoped registration for Claude Code, Codex, and OpenCode. Configuration follows the project: each project has its own `mcp-jumpserver.yaml` (JumpServer connection and asset allowlist) and its own tool approval settings, and they do not affect each other. The following has been verified with Claude Code 2.1.358, Codex 0.180.0, and OpenCode 2.6.6.

### 5.1 Before you start

1. Prepare the configuration file as described in "4. `mcp-jumpserver.yaml` Configuration", place it in the project directory, and note its absolute path. The project directory is written as `/absolute/path/to/project` below.
2. Pick one way to run the server:
   - npm package (5.2): no install or build; the client starts it with `npx`.
   - Local source (5.3): clone the repository and build it first; the repository directory is written as `/absolute/path/to/mcp-jumpserver` below.
3. Run the commands in 5.2 or 5.3 from the project directory.

### 5.2 Option 1: npm package

#### 5.2.1 Claude Code

Run from the project directory:

```bash
claude mcp add mcp-jumpserver -s project \
  -e MCP_JUMPSERVER_CONFIG=/absolute/path/to/project/mcp-jumpserver.yaml \
  -- npx -y mcp-jumpserver
```

This writes `.mcp.json` in the project directory, leaving any other servers already in the file unchanged:

```json
{
  "mcpServers": {
    "mcp-jumpserver": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "mcp-jumpserver"],
      "env": {
        "MCP_JUMPSERVER_CONFIG": "/absolute/path/to/project/mcp-jumpserver.yaml"
      }
    }
  }
}
```

- The first time the project is used, Claude Code asks for approval of the servers in `.mcp.json`; they are not loaded until approved.
- The working directory of the server process is the project directory, so a relative `MCP_JUMPSERVER_CONFIG` such as `mcp-jumpserver.yaml` is resolved against the project directory.
- When a server with the same name already exists, the command does not overwrite it; run `claude mcp remove mcp-jumpserver -s project` first.

#### 5.2.2 Codex

Codex supports project-scoped configuration, and the start command can be `npx` directly. However, `codex mcp add` only writes the global `~/.codex/config.toml` and has no option to choose the write location, so for project-scoped configuration create `.codex/config.toml` in the project directory by hand:

```toml
[mcp_servers.mcp-jumpserver]
command = "npx"
args = ["-y", "mcp-jumpserver"]

[mcp_servers.mcp-jumpserver.env]
MCP_JUMPSERVER_CONFIG = "/absolute/path/to/project/mcp-jumpserver.yaml"
```

- It only takes effect for trusted projects. The first time you start `codex` in the project, choose to trust it when prompted; `.codex/config.toml` is not read in an untrusted project.
- Tool approval is configured per project. Codex asks for approval on every tool call by default, and non-interactive mode (`codex exec`) cannot show an approval prompt, so approvals must be granted in advance:

```bash
codex exec -c 'mcp_servers.mcp-jumpserver.default_tools_approval_mode="approve"' "your task description"
```

Alternatively, add `default_tools_approval_mode = "approve"` under `[mcp_servers.mcp-jumpserver]` in `.codex/config.toml`, or set `approval_mode` per tool under `[mcp_servers.mcp-jumpserver.tools.<tool name>]`. Valid values are `auto`, `prompt`, `writes`, and `approve`.

#### 5.2.3 OpenCode

Run from the project directory:

```bash
opencode mcp add mcp-jumpserver \
  --env MCP_JUMPSERVER_CONFIG=/absolute/path/to/project/mcp-jumpserver.yaml \
  -- npx -y mcp-jumpserver
```

This writes `opencode.json` in the project directory, leaving the other settings already in the file unchanged:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "mcp-jumpserver": {
        "type": "local",
        "command": ["npx", "-y", "mcp-jumpserver"],
        "environment": {
          "MCP_JUMPSERVER_CONFIG": "/absolute/path/to/project/mcp-jumpserver.yaml"
        }
      }
    }
  }
}
```

When a server with the same name already exists, the command overwrites it.

To pin an npm version, write `mcp-jumpserver@<version>` instead of `mcp-jumpserver` in the command (the current published version is 0.0.2). With a global install, the part after `--` can be just `mcp-jumpserver`.

### 5.3 Option 2: local source

First clone the repository and build it as described in "3. Installation":

```bash
git clone https://github.com/xesam/mcp-jumpserver.git
cd mcp-jumpserver
npm install
npm run build
```

The entry point is `dist/index.js` in the repository directory. The three sections below differ from 5.2 only in the start command.

#### 5.3.1 Claude Code

Run from the project directory:

```bash
claude mcp add mcp-jumpserver -s project \
  -e MCP_JUMPSERVER_CONFIG=/absolute/path/to/project/mcp-jumpserver.yaml \
  -- node /absolute/path/to/mcp-jumpserver/dist/index.js
```

The write location and the notes are the same as in 5.2.1, with `command` set to `node` and `args` set to `["/absolute/path/to/mcp-jumpserver/dist/index.js"]`.

#### 5.3.2 Codex

Create `.codex/config.toml` in the project directory by hand:

```toml
[mcp_servers.mcp-jumpserver]
command = "node"
args = ["/absolute/path/to/mcp-jumpserver/dist/index.js"]

[mcp_servers.mcp-jumpserver.env]
MCP_JUMPSERVER_CONFIG = "/absolute/path/to/project/mcp-jumpserver.yaml"
```

The trust requirement and approval behavior are the same as in 5.2.2.

#### 5.3.3 OpenCode

Run from the project directory:

```bash
opencode mcp add mcp-jumpserver \
  --env MCP_JUMPSERVER_CONFIG=/absolute/path/to/project/mcp-jumpserver.yaml \
  -- node /absolute/path/to/mcp-jumpserver/dist/index.js
```

It is written to the same place as in 5.2.3, with `command` set to `["node", "/absolute/path/to/mcp-jumpserver/dist/index.js"]`.

### 5.4 Verifying the setup

Run from the project directory:

1. Confirm that the server is registered:

   | Client | How to check |
   |---|---|
   | Claude Code | `claude mcp get mcp-jumpserver`; `Scope` should be `Project config` |
   | Codex | `codex mcp get mcp-jumpserver` |
   | OpenCode | Check `mcp.servers.mcp-jumpserver` in `opencode.json` in the project directory |

   In OpenCode 2.6.6, `opencode mcp list` prints only `No MCP servers configured` for project-scoped configuration too, so it cannot be used to confirm registration; check the configuration file directly instead.

2. In a client session, ask it to call the `list_sessions` tool of `mcp-jumpserver`. The expected result is `{"sessions": []}`. This step does not connect to JumpServer.
3. For a full verification (logging into an asset and running a command), see "6.1 Connection flow". The repository's [example project](example/README.md) (in Chinese) provides a ready-to-use verification prompt.

### 5.5 Common setup problems

- In Claude Code, `mcp-jumpserver` shows `⏸ Pending approval`: the server in `.mcp.json` has not been approved yet. Start `claude` in the project directory and approve it when prompted.
- In Codex, the project-scoped configuration is not visible: the project is not trusted. Start `codex` in the project directory and choose to trust it.
- `mcp-jumpserver` or its tools are not visible in the client: first confirm the server is registered as described in 5.4, then restart the client.
- The server fails to start and the log contains `config file not readable`: the file that `MCP_JUMPSERVER_CONFIG` points to is not readable. Server logs are written to stderr and can be viewed in the client's MCP logs.
- `connect` returns `asset_not_allowed`: the `asset` argument of `connect` must match a name in `assets.allowed` exactly.
- `connect` returns `ssh_not_found` or `pty_spawn_failed`: see "3.1 Troubleshooting".
- The npm option fails in an offline environment: `npx` needs to download the package on first run. Use the local source option (5.3) instead, or run `npm install -g mcp-jumpserver` first and then replace the part after `--` in the command with `mcp-jumpserver`.

## 6. Tools

The server provides the following 8 tools. After `connect` returns, the session is in the `interactive` state and `execute` cannot be called directly — the steps in "6.1 Connection flow" must be completed first.

| Tool | Purpose |
|---|---|
| `connect` | Open or reuse a session, returning its `session_id` and the terminal text from the first login screen |
| `send_input` | Send input to the terminal during login, returning the terminal text produced since the last call |
| `confirm_shell` | Confirm that the target host's shell has been reached, making the session executable |
| `execute` | Run a command in a ready session |
| `cancel` | Interrupt a running command |
| `get_session` | Query a session's state |
| `list_sessions` | List sessions belonging to the current MCP client |
| `close` | Close a session and release its resources |

### 6.1 Connection flow

The login interaction is driven by the caller (the agent on the MCP client side); the server does not parse any menu or shell prompt format:

1. Call `connect(asset)`. It returns `session_id`, `status: "interactive"`, and `output` (the terminal text from the first login screen). Calling it again for the same asset reuses the existing session: reusing an `interactive` session also returns its current `output`; reusing a `connected` / `busy` session returns no `output`, and `execute` can be called directly without repeating the connection flow.
2. Read `output` and call `send_input(session_id, input, enter?, wait?)` step by step (searching for the asset, picking it from a list, picking an account, entering a password or MFA code, and so on). `input` is written to the terminal as-is; `enter` appends Enter by default. Each call returns the terminal text produced since the last call; output can arrive in parts, and a single call may return only part of it, with the rest returned by a later call. To only read new output without sending anything, pass an empty `input` with `enter: false`.
3. Once `output` shows that the target host's shell has been reached, call `confirm_shell(session_id)`. `confirm_shell` types a one-line `printf` command followed by Enter into the terminal, so never call it at a password or MFA prompt or while still in a menu; otherwise that line is handled as input by whatever screen is showing.
4. On success it returns `ready: true`, the session becomes `connected`, and `execute` can be used. The result also includes `hostname` and `prompt_line`, plus a `warning` field when neither contains the declared asset name — this means the session may be on a different host and should be confirmed with the user before executing commands; it is only a hint and does not prevent the session from becoming `connected`. On failure it returns `ready: false` with the terminal text produced since the probe, and this is not an error: the session stays `interactive`. The probe command has by then been handled as input by whatever screen was showing, so `send_input` can continue from there.

Example (JSON-RPC envelope omitted; only arguments and results are shown):

```jsonc
// 1. Open the connection
connect({ "asset": "web-01" })
// => { "session_id": "sess_...", "asset": "web-01", "status": "interactive", "reused": false, "output": "Select host:" }

// 2. Enter the asset name
send_input({ "session_id": "sess_...", "input": "web-01" })
// => { "session_id": "sess_...", "output": "Last login: ...\n[root@web-01 ~]#", "truncated": false, "session_state": "interactive" }

// 3. Confirm the target shell
confirm_shell({ "session_id": "sess_..." })
// => { "session_id": "sess_...", "ready": true, "session_state": "connected", "hostname": "web-01", "prompt_line": "[root@web-01 ~]#" }

// 4. Run a command
execute({ "session_id": "sess_...", "command": "pwd" })
// => { "session_id": "sess_...", "exit_code": 0, "stdout": "/root", "duration_ms": 12, "truncated": false, "session_state": "connected" }
```

Behavior:

- The connection flow must be completed before executing commands. Calling `execute` or `cancel` while `interactive` returns the error code `session_not_ready`; `send_input` and `confirm_shell` are only available while `interactive`, returning `session_not_interactive` otherwise.
- If the `ssh` process exits between calls during login (for example, the bastion host disconnects after a failed MFA check), the session becomes `disconnected`. If there is terminal text that has not been returned yet, the next `send_input` writes nothing and returns only that text, with `session_state` set to `disconnected`; later `send_input` and `confirm_shell` calls return `session_disconnected`.
- `execute` does not reconnect automatically. After a disconnection, call `connect` again explicitly.
- Commands within a session, including login steps, run serially. While a session is busy, a new `execute` is rejected with `session_busy` rather than queued; wait and retry, or check the state with `get_session`.
- A command timeout does not stop the remote command, and the session stays busy. Call `cancel` to interrupt it, or wait for it to finish.
- `cancel` sends Ctrl+C and then confirms the command ended using a probe marker. The remote process may ignore the signal and consume the probe command itself, in which case the result has `cancelled` set to `false`.
- Commands run in a pseudo-terminal, so the `stdout` field returned by `execute` contains both standard output and standard error, and the two cannot be told apart.
- Output beyond `output_limit` is truncated, and the result has `truncated` set to `true`.

## 7. Development

```bash
npm run check
npm run check:scripts
npm test
node scripts/smoke.mjs
```

The end-to-end test requires a reachable JumpServer and a permitted asset:

```bash
MCP_JUMPSERVER_CONFIG=/path/to/mcp-jumpserver.yaml \
JUMPSERVER_MCP_TEST_ASSET=asset-name \
node scripts/e2e.mjs
```

If logging into that asset needs more steps than just the asset name (for example picking from a list or choosing an account), provide the further inputs with `JUMPSERVER_MCP_TEST_LOGIN_INPUTS`, comma-separated:

```bash
JUMPSERVER_MCP_TEST_LOGIN_INPUTS=1,1 node scripts/e2e.mjs
```

Two of its checks depend on a real bastion-host environment and cannot be verified by the unit or smoke tests: `300-column echo is parsed` verifies that the bastion host forwards terminal window-size changes to the target host (`confirm_shell` widens the terminal from 200 columns to 2048 before sending its probe command, to keep long command echoes from wrapping, and reverts to 200 columns if the probe fails); the `cancel` checks verify that the probe command still works after Ctrl+C is forwarded through the bastion host.

## 8. Security

This server provides remote shell access. Apply least-privilege access controls in JumpServer and restrict the configured asset allowlist. The allowlist only checks the asset name declared in `connect`; every host reachable by the bastion account can be reached through `send_input`, so access control must be enforced in JumpServer. While a session is `interactive`, `send_input` can write arbitrary text to the terminal, including shell commands; require the same approval level for `send_input` as for `execute` in the MCP client. Keep configuration files and SSH credentials out of source control. Credentials are not written to application logs: `send_input`'s input text and any terminal text are never logged; only the session id, state changes, and input length are recorded.
