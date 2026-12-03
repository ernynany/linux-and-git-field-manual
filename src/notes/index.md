# My notes

Basic git operations to push the field manual to GitHub Pages. The manual is built with mdBook, which is a static site generator for books written in Markdown.

1. Create an empty public repository on GitHub. Don't add a README or licence. It has to be public, because GitHub Pages is free only for public repos.
2. Turn Pages on. In that repo, go to **Settings → Pages** and set Source to **GitHub Actions**.
3. **Unzip and push**:
```bash
unzip linux-field-manual.zip && cd linux-field-manual
git init -b main
git add .
git commit -m "Publish the field manual as an mdBook"
git remote add origin https://github.com/ernynany/linux-field-manual.git
git push -u origin main
```