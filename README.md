# ODS6001 – Python in the browser (JupyterLite)

Runnable Python examples for ODS6001 Programming Fundamentals. Everything runs in the
student's browser: there is no install, no account and no server.

Live site: `https://<your-github-username>.github.io/ods6001-lite/`

## Publish it (one time, ~10 minutes)

1. On GitHub, create a new **public** repository named `ods6001-lite`.
2. Upload everything in this folder, including the hidden `.github` folder, so that
   `.github/workflows/deploy.yml` exists. (In the GitHub web UI, use "Add file → Upload files" and drag
   the whole folder in, or use `git push`.)
3. Go to **Settings → Pages** and under **Build and deployment → Source** choose **GitHub Actions**.
4. Go to **Actions**, open "Build and deploy JupyterLite" and click **Run workflow**. It takes about
   2 minutes. When it's green, the site is live.

Every time you add or change a notebook and push, the site rebuilds automatically.

## Add a new example

Put notebooks in `content/`, one folder per week:

```
content/
  week01/variables_types_casting.ipynb
  week02/...
```

## Links and embeds for Blackboard

Replace `USER` with your GitHub username.

**Open a notebook (link, new tab):**
```
https://USER.github.io/ods6001-lite/notebooks/index.html?path=week01/variables_types_casting.ipynb
```

**Embed a notebook inside a Blackboard page:**
```html
<iframe src="https://USER.github.io/ods6001-lite/notebooks/index.html?path=week01/variables_types_casting.ipynb"
        width="100%" height="650" style="border:1px solid #ccc"></iframe>
```

**Embed a small live console with starting code** (good for 3–10 line snippets):
```html
<iframe src="https://USER.github.io/ods6001-lite/repl/index.html?kernel=python&toolbar=1&execute=0&code=age%20%3D%2030%0Aprint(type(age))"
        width="100%" height="350" style="border:1px solid #ccc"></iframe>
```
`code=` is URL-encoded Python (`%0A` = new line). `execute=0` shows the code without running it,
so students press Shift+Enter themselves. Remove it to auto-run.

## Things to know

- Students' edits are saved in **their own browser** only. Nothing is submitted. Graded work stays in
  the Codespace and Blackboard.
- The first load takes 5–15 seconds while Python downloads, and later loads are faster.
- `input()` and file reading work differently from normal Python here. Test those examples before
  you use them, and keep input-heavy programs in the Codespace.
- Private/incognito windows (especially Firefox) may not keep saved changes.
# ods6001-lite
