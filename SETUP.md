# Push Corpus to GitHub

## Step 1 — Create the repo on GitHub

Go to https://github.com/new and create a repository:
- Repository name: `Corpus`
- Keep it empty — do NOT initialize with README / .gitignore / license (we already have them)
- Visibility: your choice

## Step 2 — Unpack these files locally

Download this folder to your machine. You should have this structure:

```
corpus-project/
├── README.md
├── LICENSE
├── .gitignore
├── package.json
├── vite.config.js
├── index.html
└── src/
    ├── main.jsx
    └── App.jsx
```

## Step 3 — Initialize and push

Open a terminal, `cd` into the `corpus-project` folder, and run:

```bash
# Initialize git
git init
git branch -M main

# Stage everything
git add .

# First commit
git commit -m "Initial commit: Corpus v2 — Council of 10 minds"

# Connect to your GitHub repo
git remote add origin https://github.com/lakshay121323/Corpus.git

# Push
git push -u origin main
```

## Step 4 — Test it runs locally first

Before pushing, verify it works:

```bash
npm install
npm run dev
```

Open http://localhost:5173 in your browser. You should see the world map.

**Important:** When running locally (outside Claude.ai), you must click "Set API Key" in the top-right and paste your Anthropic API key. Get one at https://console.anthropic.com.

## Step 5 — Deploy to GitHub Pages (optional)

GitHub Pages needs a small tweak because Vite builds assume the app is at root, but GH Pages serves at `/Corpus/`:

Edit `vite.config.js`:
```js
export default defineConfig({
  plugins: [react()],
  base: '/Corpus/',  // ← change this from './'
  ...
});
```

Then:

```bash
npm run build

# Install gh-pages tool
npm install --save-dev gh-pages

# Add to package.json scripts:
# "deploy": "gh-pages -d dist"

npm run deploy
```

Enable GitHub Pages in repo Settings → Pages → Source: gh-pages branch.

Site will be at https://lakshay121323.github.io/Corpus/

## Alternative deploys

- **Vercel**: connect the repo, zero config, works out of the box
- **Netlify**: drag-drop the `dist/` folder or connect the repo
- **Cloudflare Pages**: connect repo, auto-deploys

For all of these, remember the BYOK note — users will need to paste their own Anthropic API key. For a production-grade deploy, add a backend proxy (see README for rationale).
