---
name: radio-show
description: Build and publish a new "No Gall . No Glory" radio show post. Creates the post from archive.org metadata, validates, builds the Jekyll site and podcast feed, commits, and asks before pushing. Use when the user wants to add, build, or push a radio show.
argument-hint: "YYYY-MM-DD [archive-identifier]"
---

# Radio show: build, commit, ask before pushing

Run from the repo root. Argument is the show date (`YYYY-MM-DD`), optionally an archive.org identifier if it isn't `DATE-no-gall-no-glory`. If no date is given, ask for it.

## Steps

1. **Create the post** (skip if `_posts/DATE-radioshow.md` already exists and only needs metadata):

       python3 scripts/new_show.py DATE [--id <archive-identifier>]

   If archive.org has no audio yet, the post is created without audio fields. Tell the user, then later run:

       python3 scripts/fetch_archive_metadata.py --all --missing-only --backup --head-fallback

2. **Validate**: `python3 scripts/check_posts.py`. Errors (exit 1) must be fixed before continuing. Date-mismatch warnings on the known catch-up posts and `2026-02-29-radioshow.md` are expected; don't fix those unprompted.

3. **Check the new post** has `categories: radio`, `audio_url`, `audio_length`, `audio_mime`, `itunes_duration`, and that the title and archive link match the show date. `feed.podcast.xml` skips radio posts without `audio_url`.

4. **Build and verify the feed**:

       bundle exec jekyll build
       xmllint --noout _site/feed.podcast.xml && echo "feed ok"

5. **Commit** only the relevant files (the new/updated post, any scripts changes). Never add `_site/` or `scripts/backups/`. Use a short message like `radio show DATE`.

6. **Ask before pushing.** Show the commit summary and end with a question such as: "Push this commit to origin/master?" Only run `git push` after the user says yes.

## Notes
- File must be named `YYYY-MM-DD-radioshow.md` (exactly one dot before `md`).
- `date:` in front matter is conventionally the day after the show; title and file name use the show date.
