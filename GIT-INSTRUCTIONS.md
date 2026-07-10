# Publishing the update (with a legacy branch)

This folder is a working git clone of `Tony-Myers/AI-for-education` with the new site applied as uncommitted changes. Nothing has been pushed. Run the following in Terminal from this folder:

```bash
cd ~/Desktop/AI-for-education-v2

# 1. Preserve the original as a legacy branch (points at the last commit, af9c771)
git branch legacy-2026-05

# 2. Review what changed
git status
git diff --stat

# 3. Optionally remove the report files before committing
#    (or keep them in the repo — they are plain markdown)
# rm EVALUATION.md GIT-INSTRUCTIONS.md

# 4. Commit and push both branches
git add -A
git commit -m "Redesign site: unify with research subsite, static content, refreshed links (July 2026)"
git push origin main
git push origin legacy-2026-05
```

GitHub Pages will redeploy from `main` automatically. The old version stays permanently available in the `legacy-2026-05` branch (viewable on GitHub, or restorable with `git checkout legacy-2026-05`). You can also tag it instead of, or as well as, branching: `git tag v1-legacy af9c771 && git push origin v1-legacy`.

To preview the new site locally before pushing: `python3 -m http.server` in this folder, then open http://localhost:8000.
