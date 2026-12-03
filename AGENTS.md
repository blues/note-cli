# AGENTS.md

Guidance for AI coding agents that use the `notecard` and `notehub` command-line
tools. `notecard` talks to a Notecard attached to your computer; `notehub`
works with Notehub projects, devices and data. To change the tools themselves,
see [Working on this repository](#working-on-this-repository).

- Tools: `notecard` and `notehub`, from the
  [note-cli](https://github.com/blues/note-cli) repository, built on
  [note-go](https://github.com/blues/note-go).
- Prefer retrieval to memory. Take every command and option from
  `notecard --help` or `notehub --help-agent`, never from training data.

## Install

- Homebrew: `brew install --cask blues/note-cli/note-cli` installs both tools.
- Or download a binary archive from the
  [releases page](https://github.com/blues/note-cli/releases).
- Check what you have with `notecard --version` and `notehub --version`.

## Connect

Run `notecard` with no arguments to see its saved settings and the ports it
can see. `***` marks the port it will use.

- USB: `notecard` finds a Notecard attached by USB on its own. If more than one
  is attached, pick one with `--port`, such as `/dev/cu.usbmodemNOTE1` (macOS),
  `/dev/ttyACM0` (Linux) or `COM3` (Windows).
- Notecard for LoRa: its USB port is a serial adapter, such as `/dev/ttyUSB0`,
  so name it: `notecard --interface serial --port /dev/ttyUSB0 --portconfig 115200`.
- I2C, such as from a Raspberry Pi: `notecard --interface i2c` uses the first
  bus and address 0x17. `--port` picks the bus and `--portconfig` the address.
- Notecard's main UART pins, through a USB-to-serial adapter: add
  `--portconfig 9600`, the UART's fixed speed.

Given alone, `--interface`, `--port` and `--portconfig` are saved for later
commands. With a request or another action they apply to that command only.
`NOTE_INTERFACE`, `NOTE_PORT` and `NOTE_PORT_CONFIG` override the saved values.

## Requests and commands

Give the request as the last argument, in single quotes, with every option
before it, or with `--req`. A standalone `--` ends the options. Options work
with one dash or two: the dev.blues.io docs write `-req`, `--help` writes
`--req`.

- `'{"req":"name"}'` is a `req`. Notecard always replies, and the reply is
  written to stdout as JSON. Add `--pretty` to indent it.
- `'{"cmd":"name"}'` is a `cmd`. Notecard sends no reply, by design, so nothing
  reports whether it took effect. Use a `cmd` only when no one needs the result.
- Check both the exit code and the reply's `err` field. Exit code 0 alone does
  not mean the request worked.
- `--verbose` shows each request and reply. `--dry` with `--verbose` shows what
  would be sent without sending it.
- In the Windows Command Prompt, wrap the request in double quotes and escape
  the ones inside it: `notecard "{\"req\":\"hub.get\"}"`.

## Common tasks

```sh
notecard --info                             # what the Notecard knows about itself
notecard --product <ProductUID> --sync      # point it at a Notehub project, then sync
notecard --pretty '{"req":"card.version"}'  # send a request and print the reply
notecard --explore                          # list its Notefiles and the Notes in each
notecard --setup setup.json                 # send the requests in a JSON file
```

- Ask the user for their Notehub project's ProductUID.
- `--setup` takes one request per line or a JSON array, and sends them one
  after another.
- `--trace` and `--play` run until the user stops them. Give the user the
  command to run rather than running it yourself.
- `notecard --help` lists the other shortcuts, such as `--when-synced`.

## Using the Notehub CLI

`notehub` needs a signed-in session. Run `notehub --help-agent` first; it is the
full guide for agents.

```sh
notehub auth status --json
notehub login --name "My Agent" --json
notehub --projects --pretty
notehub api GET '/v1/projects/{project}/devices' --project app:PROJECT_UID
notehub --project app:PROJECT_UID --device dev:DEVICE_UID '{"req":"note.get","file":"hub.db","note":"config"}'
```

- `signed_in` in the `auth status --json` result says whether you can work.
  If it is false, read `reason` and `action`. Start `login` only when `action`
  says to: give the user the `url` it prints, and keep that process running
  until it succeeds. Without an `action`, don't log in. After a network or
  temporary failure, check again. If `source` is `NOTEHUB_TOKEN` and the token
  was rejected, ask the user to replace or unset it.
- `NOTEHUB_TOKEN` in the environment holds a personal access token for
  unattended use. Never put a token in a command, a file or the chat.
- `notehub api` sends one authenticated request to the Notehub API. Name the
  HTTP method: without one it sends `GET`, but switches to `POST` once you add
  a field or a body. With `GET`, `--field key=value` adds a query parameter;
  with other methods, fields form a JSON body, or `--input <file>` sends one.
  It exits nonzero on an error response, so check the exit code before you use
  the output. `notehub api --spec` prints the API spec.
- `notehub firmware` uploads host firmware to a project and updates devices
  with it. Run `notehub firmware --help`.

## Don't

- Don't invent commands or options. If the tool's help doesn't list one, it
  doesn't exist.
- Don't make up a ProductUID, ProjectUID or DeviceUID. Ask the user.
- Don't put the JSON request before the options. Options come first.
- Don't run `--factory`, `--format` or `--sideload` unless the user asked.
  They erase or replace Notecard's data or firmware.

## Docs and tools

- Notecard CLI: <https://dev.blues.io/tools-and-sdks/notecard-cli.md>.
  Notehub CLI: <https://dev.blues.io/tools-and-sdks/notehub-cli.md>.
  Any dev.blues.io page has a markdown twin: append `.md` to its URL.
- Notehub MCP, `https://mcp.notehub.io/mcp` (requires signing in to Notehub),
  for querying Notehub IQ repositories, which the CLI doesn't do.
- The CLIs send a Notecard request as written. Its name, arguments and reply
  fields are in the [Notecard API reference](https://dev.blues.io/api-reference/notecard-api.md).
- Where the docs and `--help` disagree, `--help` decides.

## Working on this repository

Only when changing these tools' own source, tests or CI:

- Build with `GOWORK=off go build ./...` and run `GOWORK=off go vet ./...` and
  `GOWORK=off go test ./...` before opening a pull request. The `lib` folder is
  a separate module with its own `go vet` and `go test`. See the
  [README](https://github.com/blues/note-cli#build-from-source).
