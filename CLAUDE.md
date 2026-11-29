# splitty

## Commits

When a change is done, commit it and push. Do not ask first. The user tests on production, so a
change that is not deployed looks broken to them. Each push to `main` deploys through
`.github/workflows/deploy.yml`. Before a push, run `node --check public/app.js` and bump the
`?v=` values in `public/index.html`.
