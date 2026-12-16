# Extension format

An extension is a folder with a `garply-extension.yaml` and the files that manifest names. This
page lists everything the manifest can say. `garply-extension check` (see
[CONTRIBUTING.md](CONTRIBUTING.md)) tells you, with a line and column, what is wrong with a
folder; it is the same code Garply runs when someone enables the extension, so what passes the
check can be enabled.

Manifests refuse keys they do not know: a typo is an error, never a setting that silently does
nothing.

## Example

```yaml
id: sentry
name: Sentry
version: "1"
description: Sentry's command-line tool, sentry-cli, in every session.
runs_on: [desktop, hosted]
category: observability
options:
  org:
    type: string
    description: The organisation's slug
    required: true
credentials:
  token:
    kind: token
    description: A Sentry auth token
session:
  env:
    SENTRY_ORG: "{options.org}"
  wrap:
    - command: sentry-cli
      env:
        SENTRY_AUTH_TOKEN: token
agent:
  knowledge: |
    Sentry organisation `{options.org}`. `sentry-cli` gets its token from Garply on each run.
```

[`extensions/sentry`](extensions/sentry) is the complete version.

## Top-level keys

| Key | Required | What it is |
|---|---|---|
| `id` | yes | Lower case letters, digits and `-`, starting with a letter or digit and not ending with `-`; at most 64 characters. **Must be the folder's name** in this catalogue. |
| `name` | yes | What Garply shows. |
| `version` | yes | Any text (`"1"`, `"2.1.0"`). Change it when you change the extension. |
| `description` | yes | One or two sentences: what the extension gives a session. |
| `runs_on` | **yes** | Where it works: a non-empty list of `desktop` and `hosted`, each at most once. `desktop` is Garply on a person's computer; `hosted` is Garply's hosted service. An extension that needs something only a person's own computer has (a command-line tool already installed there, a local service) says `[desktop]`. A manifest without `runs_on` is not valid. |
| `category` | no | Which group Settings shows it in: a slug (lower case letters, digits and `-`, at most 32) from [`categories.yaml`](categories.yaml). Without one, or with one a Garply does not know, it shows under a general group. |
| `options` | no | What the person sets when they enable it. |
| `credentials` | no | Secrets the extension needs. |
| `session` | no | Files, environment variables and wrapped commands in each session. |
| `agent` | no | What the agent is told. |

`image`, `hooks`, `agent.skills` and `agent.mcp` are reserved for later: a manifest that uses
one is refused, so an extension that needs them says so instead of half working.

Whether an extension is **listed**, so that Garply shows it, is the maintainers' decision in
[`catalogue.yaml`](catalogue.yaml), never a key of the manifest.

## `options`

A map from the option's name (lower case letters, digits and `_`, starting with a letter) to:

| Key | What it is |
|---|---|
| `type` | `string`, `url`, `bool`, `enum` or `list` (several values, each a line of text: npm scopes, for example). |
| `description` | Shown beside the field. Optional for the checker, but write one: it is all the person sees. |
| `required` | `true` if the person must set it. Not for a `bool`, which is off by default. Not together with `default`. |
| `default` | The value when none is set. Must be valid for the type. |
| `values` | For `enum` only: the allowed values, each different and not empty. |

There is no option type for a secret. Anything secret is a **credential**.

## `credentials`

A map from the credential's name (as option names) to:

| Key | What it is |
|---|---|
| `kind` | What the session receives: `token` (a secret string), `basic` (user and password), `gcp-access-token` (a Google access token) or `aws-credentials`. |
| `description` | What it is and which permissions it needs. Optional for the checker, but write one. |

Your extension only **names** a credential and its kind. Where it comes from (a value the person
pastes in Settings, a command on their computer, a cloud identity) is the person's choice, made
in Settings; an extension cannot choose it, and cannot read a credential it was not given.
Sessions get a credential only when a command needs it, through a wrapper or a helper script,
and it is never written to a file by Garply.

## `session`

What each session gets, written at every agent start.

### `session.files`

A list of files written in the agent's home folder:

| Key | What it is |
|---|---|
| `path` | Required. Starts with `~/`. May use only `{instance}`. Not inside `~/.garply`, `~/.claude`, `~/.codex`, `~/.gemini` or `~/.devin`, which are Garply's and the agents'. No empty, `.` or `..` parts. |
| `content` or `template` | Exactly one. `content` is the text inline; `template` is the name of a file in your extension's folder. Both are [templates](#templates). |
| `mode` | `replace` (the default): the file is wholly Garply's. `merge`: Garply writes its own marked block and leaves the rest of the file alone, for a file the agent or the person also edits (`~/.npmrc`). |
| `comment` | For `merge` only: how the block's marker lines are commented: `#` (default), `;`, `//`, `--`, `%`, `"`, or `<!--` for Markdown. |
| `executable` | `true` for a script. |
| `when` / `unless` | An option's name, or a list of names: write the file only while each option is set (text not empty; a `bool` on), or while none is. |
| `each` | The name of a `list` option: write the entry once for each item, `{options.NAME}` being that item. |

Several entries may write the same file (`~/.npmrc`, with `mode: merge`) if they agree on `mode`, `comment` and `executable`; their contents are joined into one block.

### `session.env`

A map from environment variable names to a [template](#templates) for the value. These variables
are set in the session's container. Names Garply or the shell own are refused: those starting
with `GARPLY_` or `GIT_`, and `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `PWD`, `HOSTNAME`. The
environment holds no secrets: use a wrapper for those.

### `session.wrap`

A list of commands to run with a credential in their environment, and only theirs:

```yaml
wrap:
  - command: sentry-cli      # a program's name on the PATH
    env:
      SENTRY_AUTH_TOKEN: token   # variable: the name of one of the extension's credentials
```

Garply puts a wrapper for the command first on the `PATH`; each run asks Garply for the
credential and starts the real command with the variable set. The variable is not in the
session's environment otherwise. The command's name may not start with `garply`, and a command
can be wrapped only once per extension. The variable's name may be a template, such as
`{credentials.token.env}` (see below), so two instances of one extension never share a variable.

## `agent`

| Key | What it is |
|---|---|
| `knowledge` | Text for the agent guide under the extension's name, a [template](#templates). |

`knowledge` is read by the agent in every session, so write it as a description of what is set
up and how to use it: which tools, which addresses, what a failure means. It does not tell the
agent to do anything about other tools, other extensions or the person; reviewers refuse it if
it does.

## Templates

Text with placeholders and nothing else: no loops, conditions or code. A placeholder is `{`, a
lower case dotted name and `}`; any other text in braces is text, so `${VAR}` and JSON stay as
they are. A placeholder Garply does not know makes the manifest invalid.

| Placeholder | Becomes |
|---|---|
| `{options.NAME}` | The option's value; empty when an optional option is not set; `true` or `false` for a `bool`; a `list`'s items joined with `, ` (the one item, inside a `session.files` entry with `each`). |
| `{options.NAME.without_scheme}` | For a `url` option: the URL without `https:`, as `.npmrc` names a registry (`//npm.example.com/path/`). |
| `{instance}` | The name the person gave this enabled copy of the extension. One extension can be enabled twice. |
| `{home}` | The agent's home folder. |
| `{credentials.NAME.helper}` | The absolute path of a script that prints that credential, for tools with a token helper hook. |
| `{credentials.NAME.env}` | An environment variable name Garply picks for that credential and instance, for `wrap`. |

## What an extension cannot do

On purpose, so that an extension stays a folder someone can review:

- run code in Garply's control plane or add anything to Garply's screens beyond the options form;
- change how Garply itself behaves (its messages, sessions or app);
- choose where a credential comes from, or read one it was not given;
- write in the home folders of Garply and the agents;
- install software into the image (reserved for later: `image`) or react to events (`hooks`).

Limits: a manifest or any file of the extension may be at most 256 KiB, an extension at most 200
files and 1 MiB. An option value is at most 4096 characters.

## What reviewers look for

A maintainer approves every pull request. A change to an extension's folder is read for:

- **Credentials.** Every helper script and wrapper receives the credential the person gave that
  extension. The scripts must send it only to the hosts the extension says it talks to, over
  HTTPS, and never print, log or store it. The pull request says which hosts those are.
- **Knowledge.** `agent.knowledge` is text in every session's guide, so it is a way to steer an
  agent. It may describe the extension and its tools; it may not give instructions about
  unrelated things, other extensions, secrets, or what to tell or hide from the person.
- **Files.** What an extension writes in a home folder, and when. Files outside `~/.config/…`
  or a tool's own config need a reason.
- **Scope.** `runs_on` must be true: `hosted` only if nothing needs the person's own computer.
- **Honest description.** The README says what the extension writes and which hosts it talks to.
- **No surprises.** No minified or generated files, binaries or obfuscated scripts. Scripts are
  short enough to read.
