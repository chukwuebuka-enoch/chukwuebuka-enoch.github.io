# Chukwuebuka Enoch: portfolio site

A single-page portfolio built with plain HTML, CSS and JavaScript. Charts use Chart.js, loaded from a CDN.

## Add your dashboard screenshots

Save PNG files in `assets/screens/` with these exact names:

- `executive-summary.png`
- `credit-risk.png`
- `fraud-detection.png`
- `portfolio-performance.png`
- `cashflow-analysis.png`
- `customer-churn.png` (the Retention & Growth project, already added)

Until a file exists, its slot shows a placeholder.

## Add your portrait

Save your photo as `assets/profile.jpg` (or `assets/profile.png`). It appears under "About me". A portrait-shaped photo (4:5) works best. If no photo exists, the slot stays hidden.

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
