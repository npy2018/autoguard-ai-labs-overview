# Publish the repositories

The downloadable archives intentionally exclude `.git` internals. Each child directory is a complete standalone repository layout.

For each repository:

```bash
cd autoguard-edge-capture
git init
git add .
git commit -m "Initial research-grade MVP"
git branch -M main
git remote add origin https://github.com/<account>/autoguard-edge-capture.git
git push -u origin main
```

Repeat with the other directory names. Create empty GitHub repositories before adding the remotes.
