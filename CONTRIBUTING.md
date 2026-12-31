# Changing the plugin

This repository publishes the Carusela plugin for Claude, for people who already installed it. New owners connect
Carusela without it: https://carusela.com/docs/mcp. `Carusela/carusela-plugin` came before it and gets no more changes.

**There are no skills here, and none are added.** What an owner's Claude knows is written in `src/lib/mcp/skills` in
Carusela's application repository, which serves it to every connected Claude with its next release.

1. Branch from `main`. The READMEs, the manifests and `.mcp.json` are edited here.
2. Raise the version in both manifests, to the same number: `plugins/carusela-club/.claude-plugin/plugin.json`
   (once) and `.claude-plugin/marketplace.json` (twice). Without a higher version nobody gets the change.
3. Run `claude plugin validate .` and `claude plugin validate plugins/carusela-club`.
4. Open a pull request to `main`. A merge is a release: it reaches everyone who turned on automatic updates.

Never put a customer's name, a token, a club id or private club content in an example or a pull request.
