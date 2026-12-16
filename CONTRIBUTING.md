# Contributing an extension

Thank you. An extension is a folder; adding one is a pull request.

## Steps

1. **Fork** this repository and create a branch.
2. **Add `extensions/<id>/`.** The `id` is lower case letters, digits and `-`, and the folder's
   name is the `id` in the manifest. The folder holds:
   - `garply-extension.yaml`, the manifest ([FORMAT.md](FORMAT.md) lists every key; `runs_on` is
     required);
   - the files the manifest names (scripts, templates);
   - a `README.md` for people browsing the catalogue: what it gives a session, what it writes,
     which hosts it talks to, which credential it needs and with which permissions.
   [`extensions/sentry`](extensions/sentry) is a small complete example.
3. **Run the checker** (below) until it passes, and commit the `index.json` it writes.
4. **Open a pull request** and fill in its template: what the extension writes, the hosts it
   talks to, its credential kinds, `runs_on`, `category`, and the version of Garply you tried it
   on.

A maintainer reviews it (what reviewers look for is at the end of [FORMAT.md](FORMAT.md)) and may
ask for changes. **Listing is the maintainers' step**: merging puts the extension in the
repository, and a maintainer adds it to [`catalogue.yaml`](catalogue.yaml) when it is ready for
everyone, so you do not edit `catalogue.yaml` or `categories.yaml`. If you need a new category,
say so in the pull request.

## The checker

`garply-extension` is the same code Garply runs when someone enables an extension, so if it
passes, Garply accepts the manifest. It comes with each Garply release as
`garply-extension-<platform>.tar.gz` (`linux-x86_64`, `linux-aarch64`, `macos-x86_64`,
`macos-aarch64`) on the [releases page](https://github.com/wildhemp/garply-site/releases), with a
`.sha256` file beside each. Unpack it and put `garply-extension` on your `PATH`, then, from the
root of your fork:

```bash
garply-extension check extensions/<id>   # as enabling it would: prints file:line:column: message
garply-extension index .                 # checks the catalogue and rewrites index.json
garply-extension index . --check         # what CI runs: fails if index.json is out of date
```

CI runs the same checks on every pull request. If `index.json` differs from what
`garply-extension index .` writes, run it and commit the result.

## Try it in Garply first

You can enable your extension before it is merged, from Settings → Extensions:

- **From a git repository:** type `github.com/<you>/extensions/extensions/<id>` and the branch,
  tag or commit of your fork, press Read, then Enable. Garply pins the commit it read.
- **From a folder on this computer** (Garply Desktop): type the absolute path of
  `extensions/<id>` in your clone, press Read, then Enable.

Say in the pull request which Garply version you tried it on.

## Changing an extension

Change its files in a pull request, and raise `version` in its manifest. Garply shows an Update
to everyone who enabled it from this catalogue when the folder's files change. Updating is
always the person's choice, never automatic.

## Co-owners

The maintainers own everything by default. If you add an extension, you can ask in the pull
request to be added as a co-owner of your folder: a line in `.github/CODEOWNERS` such as
`/extensions/<id>/ @maintainer @you` means either of you can approve changes to it. Only the
maintainers change `.github/`, `catalogue.yaml` and `categories.yaml`.

## Withdrawing

If an extension is unsafe or broken, a maintainer marks it `withdrawn` in `catalogue.yaml` with a
reason. Garply then stops it in every session of everyone who enabled it, and shows the reason.
It resumes if it is listed again.

## Security

Extensions run with the credentials people give them, and their `agent.knowledge` is read by
agents in every session. Keep an extension small and readable, send credentials only to the hosts
it names, and never print or store them. Report a problem with a listed extension privately
through this repository's security advisories rather than in a public issue.
