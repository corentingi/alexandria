# ADR-0024 — yt-dlp is updated every week, and :latest follows it

- **Status:** Accepted (completes ADR-0021)
- **Date:** 2026-12-11

## Context

YouTube changes its player and its bot detection every few weeks, and yt-dlp releases
follow. Six weeks after 0.2.0 shipped with yt-dlp 2026.10.26, a NAS got "Sign in to
confirm you're not a bot" on every video; two yt-dlp releases had come out since. The
version was pinned by `poetry.lock`, and its constraint (`<2027.0.0`) would also have
refused every release from January on, since yt-dlp versions are dates.

## Decision

- The constraint is `yt-dlp[default] >=<version>`, with no upper bound.
- A scheduled workflow (`update-yt-dlp.yml`, Mondays, or by hand) runs
  `poetry update yt-dlp yt-dlp-ejs`. If the lock file changed and the checks pass, it
  commits `build(deps): update yt-dlp to <version>` to main and starts the image build,
  so `ghcr.io/…/alexandria:latest` carries a yt-dlp at most a week old.
- Version tags (`:0.2.1`) stay frozen: an image never changes under a version. An
  installation that saves YouTube videos should follow `:latest` and pull it now and
  then, or move to each release.
- The lock file still pins the exact version, so a build is reproducible and a bad
  yt-dlp release can be reverted with one commit.

## Cost

- Main gets a bot commit most weeks.
- The tests run against a fake yt-dlp (no network), plus the real format selector
  offline: a yt-dlp release that breaks YouTube extraction itself is not caught
  before it ships. Reverting the commit and starting the workflow restores the last one.
- Updating does not guarantee YouTube stops asking: the check is mostly per IP address.
  Proof-of-origin tokens or cookies (ADR-0021) remain the next steps if it does not.
