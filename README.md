# Wrapped Guess

An independent fan-made music quiz for friends. Create a personalized Spotify Wrapped challenge, share one link with everyone, and let them rank your favorites or choose answers. Built with React, TypeScript, HTML, CSS and Vite. No Spotify credentials, API keys, backend or paid hosting needed.

## Run on your computer

1. Install Node.js 22 LTS (or newer supported LTS), Git, and VS Code if needed. Verify `node -v` and `npm -v` in the terminal. Node 22 is recommended for the included tests.
2. Extract the ZIP and open the `wrapped-guess` folder in VS Code (File > Open Folder). The folder containing `package.json` must be your working directory.
3. Open Terminal > New Terminal and run:

```bash
npm install
npm run dev
```

Open the Local URL Vite prints, usually `http://localhost:5173/`. Keep the terminal running. Try the demo or create your own quiz. To stop the local server, press Ctrl+C.

```bash
npm test       # tests for ranking, validation, scoring and URL sharing (Node 22+)
npm run build  # full TypeScript check and production build
npm run preview # optional local production preview
```

## Publish on GitHub Pages

1. On GitHub, create a new **public** repository called `wrapped-guess`. Leave it empty (do not initialize README, license or gitignore). Keep your existing local project README and workflow.
2. In VS Code's terminal, inside the project, run:

```bash
git init
git add .
git commit -m "Launch Wrapped Guess"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/wrapped-guess.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Sign into GitHub if prompted. If Git needs your identity, use `git config --global user.name "Your Name"` and `git config --global user.email "your GitHub email or noreply address"` then retry the commit.

3. In your repo, go to Settings > Pages > Build and deployment > Source and select **GitHub Actions**. The existing `.github/workflows/deploy.yml` builds and publishes the site. If the first push ran before Pages was enabled, go to Actions > Deploy to GitHub Pages > Run workflow (or rerun the failed workflow).
4. Open the Pages link after the workflow succeeds: `https://YOUR-USERNAME.github.io/wrapped-guess/`. Create your real quiz from that URL, not localhost. A localhost link cannot be opened by friends on their devices.
5. After making changes, use `git add .`, `git commit -m "Describe changes"`, and `git push`. The workflow deploys the update automatically. Commit the generated `package-lock.json` from your first npm install for reproducible dependency versions. You can change the workflow install step to `npm ci` after committing the lockfile.

## How to play

- The homepage offers creator and friend roles. The friend role becomes playable when a personal quiz link is present. A demo link is available on the ordinary homepage.
- Creator: enter your display name and year. Add whichever categories apply to you. For Top 5 lists, enter the real five in order and five plausible wrong answers; smaller lists have twice as many options as correct answers. For other questions, enter the real result and three wrong options. Use custom questions for other Wrapped results or additional details. All options are shuffled when publishing.
- Copy the published URL and send the **same link** to every friend. Friends choose the friend role, select ranked answers or multiple choices and get a score with an answer breakdown. They can copy their score as a message to send to you. The creator can reopen their most recent quiz in the same browser and preview it.
- Points: 2 for every exactly positioned answer or correct single answer, 1 for a real ranked item in a different position, 0 otherwise. The final percentage is earned points divided by maximum points.

## Limitations and design choices

GitHub Pages serves static files. Quiz data is encoded in a URL fragment (`#quiz=...`) using URL-safe Base64, with gzip compression when supported. The URL is the data store: no server registration is necessary, and the link works on another device. The public link contains the answers, so anyone who decodes it can cheat. Do not enter private information. Very large quizzes may exceed messaging-platform URL limits; select fewer categories or use shorter answer text. A modern browser is needed to open compressed links.

The site remembers drafts and up to 12 created link records in local browser storage (the most recent is directly accessible). It does not have secure owner accounts, a global leaderboard, or automatic result collection. Friends must share their scores manually. Edits generate a new link and do not overwrite old links. GitHub Pages alone cannot provide short, permanent editable links or secure shared data. To add those capabilities, introduce a backend with a database (e.g. Supabase or Firebase), access controls, and server-side scoring.

The included categories reflect the 2026 Spotify Wrapped features, older recaps, and optional user-provided stats. Not every category is available to every listener; skip any you don't have. No Spotify data is fetched or imported. This is not an official Spotify product.

## Project structure

```
wrapped-guess/
  .github/workflows/deploy.yml  # automatic Pages deployment
  src/
    App.tsx                    # homepage, editor, game, results
    quiz.ts                    # categories, ranking, encoding, validation
    styles.css                 # responsive design
    main.tsx                   # React entry point
  tests/quiz.test.ts           # automated logic tests
  index.html
  package.json
  tsconfig.json
  vite.config.ts               # relative base supports GitHub project Pages
```

Official references: [Spotify 2026 Wrapped features](https://newsroom.spotify.com/2026-12-02/2026-wrapped-user-experience/), [Spotify listening-stat explanations](https://newsroom.spotify.com/2026-12-02/wrapped-explained-listening-receipts/), [Vite GitHub Pages deployment](https://vite.dev/guide/static-deploy).
