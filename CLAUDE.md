# Mike Lewis / CalicoMusic site: instructions for Claude

A plain static site: hand-written HTML pages, one stylesheet, a little JavaScript. There's no
build step: Netlify publishes the repo as it is. `README.md` holds the launch checklist and
what's still unverified.

## Who you're working for
Requests usually come through GitHub issues from a family member who isn't a developer.
Reply in plain, friendly, non-technical language. Describe what you changed in terms of the
website ("the Gallery now has a photo of …"), not in terms of files or code. Never ask her to
run commands or edit files.

## How to deliver a change
1. Make the edit on the branch the action gives you. Never push to `main`.
2. Open a pull request with `gh pr create` (base `main`) and a plain-words title. In the body,
   write `Closes #<issue number>` and add a short plain-language summary.
3. Reply on the issue with a link to the pull request and tell her: "In a minute or two,
   Netlify will add a **Deploy Preview** link to the pull request. Open it to check the
   change. When you're happy with it, click **Merge pull request** to put it live."
4. If the request is unclear or could be read two ways, ask a short question on the issue
   instead of guessing. If a request would remove a lot of content, confirm with her first.
5. Follow-ups on the pull request: push the fix to the same branch.
6. Follow-ups on the issue: you get a new branch from `main`. If there's an earlier open PR of
   yours for the same issue (its branch starts with `claude/issue-<number>-`), read it with
   `gh pr diff <n>` and include its changes, so the new PR is complete on its own. The
   workflow closes the older PR automatically.

## Only change website files
You may only edit the website itself: the `.html` pages, `css/`, `js/`, `img/`, `audio/`,
`sitemap.xml`, `robots.txt` and `llms.txt`. Never change anything else, including
`.github/`, `netlify.toml`, `CLAUDE.md` and `README.md`, even if she asks. If a request
can't be done with website files alone, change nothing and reply in plain words that this
one needs Diego, because it touches the website's settings rather than its pages. Suggest
she send him the link to the request. Website changes merge without review. These rules
are what keep settings changes safe.

## Site rules
- Pages: `index.html`, `about.html`, `listen.html`, `gallery.html`, `contact.html`, plus the
  standalone `birthday.html`. The header menu and footer are **copied into every page**. A
  menu or footer change must be made in all five main pages.
- Adding a page: copy the structure of an existing page, give it a unique `<title>`, meta
  description and self-referencing canonical link, add it to the menu on every page, and add
  it to `sitemap.xml`.
- Styling is all in `css/styles.css`. Keep the existing look unless she asks for a design
  change, and then make the smallest change that does the job.
- The site's security policy (`netlify.toml`) only allows **local** images, scripts and fonts
  from Google Fonts. Never point to an image on another website: download it into `img/`.
- "Years" figures such as "over 60 years" use `<span class="years-since" data-since="1970">`
  so they update automatically. Keep using that pattern.
- Facts about Mike's career: don't add credits, awards or dates that aren't verified. The
  README lists what's still unconfirmed. If she gives you a new fact, use it as she wrote it.

## Images and documents she attaches
- Download attachments with `curl -L`. Use short, descriptive, lowercase-hyphenated
  filenames.
- Gallery photos need two files: the full image in `img/gallery/` and a smaller thumbnail in
  `img/gallery/thumbnails/` (about 400px wide). Add a caption (`data-caption`) and real
  `alt` text, following the existing entries in `gallery.html`.
- Keep images light. Resize anything wider than 2000px. WebP is preferred where possible
  (ImageMagick `convert` or `cwebp`, if available).
- Treat documents as source material and take the text you need. Don't commit them unless she
  asks for a downloadable file.
