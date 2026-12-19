# Chukwuebuka Enoch: portfolio site

A single-page portfolio built with plain HTML, CSS and JavaScript. Charts use Chart.js, loaded from a CDN.

## Add your dashboard screenshots

Save PNG files in `assets/screens/` with these exact names:

- `executive-summary.png`
- `credit-risk.png`
- `fraud-detection.png`
- `portfolio-performance.png`
- `cash-flow.png`

Until a file exists, its slot shows a placeholder.

## Add your email, LinkedIn and CV

Open `index.html`, find this line near the bottom, and fill in the values:

```js
var LINKS={email:'',linkedin:'',cv:''};
```

- `email`: your email address
- `linkedin`: your full LinkedIn profile URL
- `cv`: the path to your CV file, for example `assets/Chukwuebuka-Enoch-CV.pdf`

Each link stays hidden until you give it a value.

## Publish

In the repo, open Settings, then Pages. Under Build and deployment, choose Deploy from a branch, pick `main` and `/ (root)`, and save. The site goes live at https://chukwuebuka-enoch.github.io within a few minutes.
