# Linux Engineering & Certification Field Manual

LFCS, RHCSA and RHCE study notes and workplace reference, published as an [mdBook](https://rust-lang.github.io/mdBook/).

**Read it online:** https://ernynany.github.io/linux-and-git-field-manual/

## Layout

```
book.toml                     book settings: title, themes, GitHub links
src/SUMMARY.md                the sidebar - every page must be listed here
src/README.md                 the Introduction (landing page)
src/01-start-here/            one folder per chapter
    index.md                  the chapter's opening page
    01-how-to-use-....md      one file per section
src/notes/                    your own notes
theme/diagrams.css            colours for the diagrams in light and dark themes
.github/workflows/deploy.yml  builds and publishes the site on every push to main
```

## Preview locally

```bash
# install mdBook once (or download a release binary from GitHub)
cargo install mdbook --version 0.5.4

mdbook serve --open     # http://localhost:3000, reloads as you save
```

## Add a note

1. Create a Markdown file, for example `src/notes/lvm-lab-2026-12-04.md`, starting with a `# Title` line.
2. List it in `src/SUMMARY.md`, indented under **My notes**:

   ```markdown
   # My notes

   - [My notes](notes/index.md)
       - [LVM lab, 4 Dec](notes/lvm-lab-2026-12-04.md)
   ```

3. Commit and push. The site updates about a minute later.

The same two steps add a page anywhere else: put the file in the chapter's folder and add its line under that chapter in `SUMMARY.md`.

## Publish

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the book and deploys it to GitHub Pages. In the repository's **Settings → Pages**, **Source** must be set to **GitHub Actions**.
