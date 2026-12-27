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

The full script runs about 48 minutes at 130 words a minute (about 51 at a slow 115), leaving time for questions.

| Time | Act |
| --- | --- |
| 0–3.5 min | Opening challenge: guess a ride fare |
| 3.5–11.5 min | Represent: the plan, vectors, images, dot products, matrices |
| 11.5–22 min | Uncertainty: noise, Gaussian, expectation, Bayes, task types, regression loss |
| 22–37 min | Learn: training, gradients, SGD, optimisers, logistic regression, likelihood, softmax |
| 37–39.5 min | Generalise: overfitting, data splits, regularisation |
| 39.5–45 min | Go nonlinear: XOR, MLP and deep networks, backpropagation |
| 45–47.5 min | Recap, further reading, bridge to computer vision |

If running late, shorten in this order: the likelihood table, dragging the XOR line, the Playground demo.

Use Slidev's presenter view for timed speaker notes. The "Go further" slide is optional reading. All data are synthetic. Each experiment runs in the browser without a backend, account or API.

## Design

- `slides.md`: lecture, equations, questions and notes.
- `components/Experiment.vue`: thirteen interactive experiments powered by Vue and JSXGraph.
- `components/XorNet.vue`: clickable network for XOR.
- `components/Step.vue`: progress bar across the five acts.
- `styles/index.css`: shared slide design.
- `package.json`: minimal dependencies.
- `.github/workflows/deploy.yml`: static deployment.

## Deploy

Under repository **Settings → Pages**, select **GitHub Actions** as the source. Run the Deploy slides workflow if it has not run automatically. Confirm a successful build and deployment before sharing the public link.

## Further reading

[3Blue1Brown](https://www.3blue1brown.com/topics/linear-algebra), [Seeing Theory](https://seeing-theory.brown.edu/), [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course), [R2D3](https://r2d3.us/visual-intro-to-machine-learning-part-1/), [Mathematics for Machine Learning](https://mml-book.github.io/).

Built with [Slidev](https://sli.dev/) and [JSXGraph](https://jsxgraph.org/).
