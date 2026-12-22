# ML Foundations

**From Math to Machine Learning** — an interactive, intuition-first introduction to linear algebra, probability, optimization and generalization.

Developed for the ANAIS 2026 opening lecture by Sushant Gautam. Designed for a mixed audience of beginners and experienced ML practitioners.

[Open the lecture](https://ml-foundations.sushant.no/)

## Run locally

Requires Node.js 22 (or a compatible newer LTS).

```sh
npm install
npm run dev
```

Build with `npm run build`. The output is in `dist/`.

## Teach in 60 minutes

| Time | Act |
| --- | --- |
| 0–5 min | Opening challenge: price a flat |
| 5–15 min | Represent: vectors, dot products, matrices |
| 15–29 min | Uncertainty: noise, expectation, Bayes, likelihood to loss |
| 29–44 min | Learn: objective, regression, gradients, SGD |
| 44–49 min | Generalize: overfitting, data splits |
| 49–57 min | Go nonlinear: logistic regression, XOR, MLP |
| 57–60 min | Recap and exit ticket |

Use Slidev's presenter view for timed speaker notes. The last slide is optional reading. All data are synthetic. Each experiment runs in the browser without a backend, account or API.

## Design

- `slides.md`: lecture, equations, questions and notes.
- `components/Experiment.vue`: twelve interactive experiments powered by Vue and JSXGraph.
- `components/Step.vue`: progress bar across the five acts.
- `styles/index.css`: shared slide design.
- `package.json`: minimal dependencies.
- `.github/workflows/deploy.yml`: static deployment.

## Deploy

Under repository **Settings → Pages**, select **GitHub Actions** as the source. Run the Deploy slides workflow if it has not run automatically. Confirm a successful build and deployment before sharing the public link.

## Further reading

[3Blue1Brown](https://www.3blue1brown.com/topics/linear-algebra), [Seeing Theory](https://seeing-theory.brown.edu/), [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course), [R2D3](https://r2d3.us/visual-intro-to-machine-learning-part-1/), [Mathematics for Machine Learning](https://mml-book.github.io/).

Built with [Slidev](https://sli.dev/) and [JSXGraph](https://jsxgraph.org/).
