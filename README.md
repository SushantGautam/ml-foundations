# ML Foundations

**From Math to Machine Learning** — an interactive, intuition-first introduction to linear algebra, probability, optimization and generalization.

Developed for the ANAIS 2026 opening lecture by Sushant Gautam. Designed for a mixed audience of beginners and experienced ML practitioners.

[Open the lecture (once Pages is deployed)](https://sushantgautam.github.io/ml-foundations/)

## Run locally

Requires Node.js 22 (or a compatible newer LTS).

```sh
npm install
npm run dev
```

Build with `npm run build`. The output is in `dist/`.

## Teach in 60 minutes

| Time | Topic |
| --- | --- |
| 0–6 min | Introduction and audience challenge |
| 6–18 min | Linear algebra |
| 18–28 min | Probability and Bayes |
| 28–39 min | ML models and loss |
| 39–46 min | Gradient descent |
| 46–54 min | Generalization and XOR |
| 54–60 min | Deep learning bridge and exit ticket |

Use Slidev's presenter view for timed speaker notes. The last slide is optional reading. All data are synthetic. Each experiment runs in the browser without a backend, account or API.

## Design

- `slides.md`: lecture, equations, questions and notes.
- `components/Experiment.vue`: nine interactive experiments powered by Vue and JSXGraph.
- `package.json`: minimal dependencies.
- `.github/workflows/deploy.yml`: static deployment.

## Deploy

Under repository **Settings → Pages**, select **GitHub Actions** as the source. Run the Deploy slides workflow if it has not run automatically. Confirm a successful build and deployment before sharing the public link.

## Further reading

[3Blue1Brown](https://www.3blue1brown.com/topics/linear-algebra), [Seeing Theory](https://seeing-theory.brown.edu/), [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course), [R2D3](https://r2d3.us/visual-intro-to-machine-learning-part-1/), [Mathematics for Machine Learning](https://mml-book.github.io/).

Built with [Slidev](https://sli.dev/) and [JSXGraph](https://jsxgraph.org/).
