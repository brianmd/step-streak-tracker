# step-streak-tracker-docs

The public GitHub Pages site for Step Streak Tracker, at <https://stepstreaktracker.murphydye.com/>, from the public repository `brianmd/step-streak-tracker`. Created 2026-12-07.

- **Everything here is public.** Never add anything personal, anything about anyone's health data, or anything from the private `step-streak` repository beyond the published pages.
- **`privacy.md` and `support.md` are generated.** Their source is `../step-streak/docs/Privacy policy.md` and `../step-streak/docs/Support.md`; run `../step-streak/bin/publish-site` to copy them here, then commit. Edit `index.md`, `README.md`, and `_config.yml` here.
- **Commits use GitHub's no-reply address** (`690930+brianmd@users.noreply.github.com`, set in this repo's git config), because a public repository shows every commit's author email. End commits with the Claude co-author line, which is how Claude shows as a contributor.
- **Sync with `git-sync`,** only when Brian asks. The only remote is `origin` on GitHub; the private `step-streak` repository is the backup of the sources.
- **The App Store links to `/privacy/` and `/support/`.** Don't move them. The site is served at that custom domain since 2026-12-07: the `CNAME` file here and the repository's Pages settings name it, and web-deploy owns the DNS record (`stepstreaktracker.murphydye.com CNAME brianmd.github.io`). The old `brianmd.github.io/step-streak-tracker/` addresses forward to it.
