# Changing the plugin

This repository is the only source of the Carusela plugin for Claude. `Carusela/carusela-plugin` came before
it, gets no more changes, and stays up for people who installed from it.

1. Branch from `main` and change the files under `plugins/carusela-club`.
2. Raise the version in both manifests, to the same number: `plugins/carusela-club/.claude-plugin/plugin.json`
   (once) and `.claude-plugin/marketplace.json` (twice). Without a higher version nobody gets the change.
3. Run `claude plugin validate .` and `claude plugin validate plugins/carusela-club`.
4. Open a pull request to `main`. A merge is a release: it reaches everyone who turned on automatic updates.
   If the skill needs a tool or a screen that is not live yet, merge after it is.

Never put a customer's name, a token, a club id or private club content in a skill, an example or a pull request.
