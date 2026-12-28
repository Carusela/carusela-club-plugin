# Changing the plugin

This repository publishes the Carusela plugin for Claude. `Carusela/carusela-plugin` came before
it, gets no more changes, and stays up for people who installed from it.

**The skills are a copy.** Their one source is `src/lib/mcp/skills` in Carusela's application repository, which
also serves them to every Claude connected to Carusela. Do not edit `plugins/carusela-club/skills` here: the next
copy overwrites it. Change the skill in the application, and copy the folder here once that change is merged.
The READMEs, the manifests and `.mcp.json` are edited here.

1. Branch from `main`. To bring the skills over, run this with the application checked out at its merged version:

   ```bash
   rsync -a --delete <application>/src/lib/mcp/skills/ plugins/carusela-club/skills/
   ```

   Name the application commit you copied from in the pull request.
2. Raise the version in both manifests, to the same number: `plugins/carusela-club/.claude-plugin/plugin.json`
   (once) and `.claude-plugin/marketplace.json` (twice). Without a higher version nobody gets the change.
3. Run `claude plugin validate .` and `claude plugin validate plugins/carusela-club`.
4. Open a pull request to `main`. A merge is a release: it reaches everyone who turned on automatic updates.
   If the skill needs a tool or a screen that is not live yet, merge after it is.

Never put a customer's name, a token, a club id or private club content in a skill, an example or a pull request.
