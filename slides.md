---
theme: default
title: From Math to Machine Learning
info: ANAIS 2026 · Interactive foundations
colorSchema: light
transition: none
mdc: true
---

# From Math to Machine Learning

### Learn by predicting, experimenting and explaining.

**ANAIS 2026 · Opening lecture · Sushant Gautam**

[Open the slides on your device](https://sushantgautam.github.io/ml-foundations/)

<!--
00:00–02:00 (2 min). Welcome. Say: no calculus mastery assumed; those who know ML should try explaining why things work. Students may follow on their own devices. Ask for a show of hands: new to ML, used ML libraries, trained models from scratch.
-->

---

# Can a machine learn a rule?

Imagine a model that predicts a house price from its area.

| Area (m²) | Price (arbitrary units) |
|---:|---:|
| 40 | 82 |
| 60 | 118 |
| 80 | 163 |

**Your challenge:** predict the price at 70 m².

<v-click>

A hand-written rule might be $y=2x$. A learned rule estimates its parameters from examples.

</v-click>

<!--
02:00–05:00 (3 min). Give 30 seconds to predict, compare with a neighbor, ask for two different rules. Expected roughly 140. Emphasize many rules fit finite data; assumptions matter. All datasets in this lecture are synthetic.
-->

---

# Today's map

<div class="grid grid-cols-2 gap-6 mt-10">

<div>

### 1 · Represent
Vectors, dot products, matrices

### 2 · Reason
Probability, uncertainty, evidence

</div>

<div>

### 3 · Learn
Models, loss, gradient descent

### 4 · Generalize
Unseen data and nonlinear models

</div>
</div>

**One question throughout:** what is the machine actually learning?

<!--
05:00–06:00 (1 min). Explain that these concepts recur in vision, language and modern AI. Invite experts to consider dimensions and assumptions.
-->

---
layout: two-cols
---

# A vector is a representation

A house might be encoded as

$$
\mathbf{x}=(70,2)
$$

70 m² and 2 bedrooms.

A vector can describe a house, pixel, token or embedding.

**Try:** move the blue point.

::right::

<Experiment kind="vector" />

<!--
06:00–09:00 (3 min). Ask what a vector of 784 numbers might describe (28x28 grayscale image). Point out that feature scaling matters; distance in raw units can be misleading. The plot uses generic coordinates, not raw house measurements.
-->

---
layout: two-cols
---

# Dot products: weighted sums

$$
\mathbf{w}^{\top}\mathbf{x}=\sum_i w_ix_i
$$

A model combines features with different weights.

For unit vectors, the dot product equals cosine similarity.

**Predict:** when does it become zero or negative?

::right::

<Experiment kind="dot" />

<!--
09:00–12:00 (3 min). Ask learners to move vectors perpendicular, parallel, opposite. Answers: perpendicular zero, opposing directions negative. For experts: unnormalized dot product also depends on length. A neuron will reuse this operation.
-->

---
layout: two-cols
---

# Matrices transform vectors

$$
A\mathbf{x}=\mathbf{z}
$$

Rows of a matrix produce weighted sums.

A collection of vectors can become a data matrix.

**Try:** change the two stretch factors and the shear.

::right::

<Experiment kind="matrix" />

<!--
12:00–16:00 (4 min). Predict effects before moving sliders. Columns of A are transformed basis vectors. Set one stretch factor to zero and shear to zero: information collapses. Advanced: rank, shape, composition. Explain X has n rows and d columns in the convention used here.
-->

---

# Quick checkpoint · representation

If $X$ contains 100 examples, each with 3 features, and $w$ contains 3 weights:

**A.** What is the shape of $X$?

**B.** What is the shape of $Xw$?

<v-click>

$X\in\mathbb{R}^{100\times3}$, $w\in\mathbb{R}^{3}$, predictions $Xw\in\mathbb{R}^{100}$.

</v-click>

<v-click>

Add a bias to every prediction: $\hat{\mathbf{y}}=Xw+b\mathbf{1}$.

</v-click>

<!--
16:00–18:00 (2 min). Give 30 seconds and ask pairs. Advanced: what changes for k output features? W is d x k. No need to cover determinants or eigenvectors live.
-->

---
layout: two-cols
---

# Probability describes uncertainty

A fair coin has $P(H)=0.5$.

But 10 flips need not produce 5 heads.

$$
\widehat p=\frac{\text{heads}}{n}
$$

**Predict:** which is more variable, 10 or 1000 flips?

::right::

<Experiment kind="coin" />

<!--
18:00–22:00 (4 min). Run 10 flips repeatedly after reset, then 1000. Explain independent Bernoulli trials and convergence in frequency, not guaranteed monotonic convergence. Expert: standard deviation sqrt(p(1-p)/n).
-->

---
layout: two-cols
---

# Evidence changes belief

Imagine a rare condition affects 1% of a population.

A test detects 90% of cases and gives false positives for 5% of healthy people.

**Vote:** after a positive result, is the chance of the condition 90%, 50%, or around 15%?

::right::

<Experiment kind="bayes" />

<!--
22:00–26:00 (4 min). Use 10,000 hypothetical people: 100 cases, 90 true positives, 495 false positives. Posterior 90/585 = 15.38%. Change prevalence. This is a hypothetical teaching example, not clinical advice.
-->

---

# Bayes in one equation

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$

| Term | Intuition |
|---|---|
| Prior | What did we believe before seeing evidence? |
| Likelihood | How compatible is the evidence with a hypothesis? |
| Posterior | What should we believe after seeing evidence? |

**ML connection:** predictions are uncertain; a score is not automatically a calibrated probability.

<!--
26:00–28:00 (2 min). Ask why a model trained on one population might mislead on another. Explain base-rate shift. Clarify likelihood is P(evidence | hypothesis), not the probability of the hypothesis.
-->

---

# What does it mean to learn?

<div class="mt-8 text-2xl">

**Data → Model → Prediction → Loss → Update**

</div>

A supervised learner receives examples $(x_i,y_i)$.

- **Regression:** predict a number.
- **Classification:** predict a category or probability.
- **Unsupervised learning:** find structure without target labels.

**Learning** means choosing parameters using data, not writing every decision rule by hand.

<!--
28:00–31:00 (3 min). Ask: spam filtering? price prediction? grouping similar images? Mention self-supervised learning uses targets derived from data; reinforcement learning uses reward feedback. Keep those as a bridge to later lectures.
-->

---
layout: two-cols
---

# Train a model yourself

$$
\hat y=wx+b
$$

**Challenge:** adjust weight and bias to fit the blue points.

Which line is best? How can we measure it without looking?

::right::

<Experiment kind="regression" />

<!--
31:00–36:00 (5 min). Students adjust slope and intercept. Ask whether two people agree on the best fit. Reveal loss as an objective; data are standardized synthetic values. Advanced: derive least squares solution or discuss convexity. Orange segments are residuals.
-->

---

# Loss turns learning into optimization

A residual is $e_i=y_i-\hat y_i$.

$$
L(w,b)=\frac1n\sum_{i=1}^{n}(y_i-wx_i-b)^2
$$

Mean squared error is one choice of objective.

**Why square errors?** They cannot cancel, and larger errors receive more weight.

<v-click>

Different objectives yield different behavior. Absolute error penalizes large residuals less aggressively.

</v-click>

<!--
36:00–39:00 (3 min). Compare residual sets [2,-2] and [0,0]. Both have mean residual zero; MSE 4 vs 0. Experts: MSE corresponds to Gaussian noise assumptions in a standard regression setting.
-->

---
layout: two-cols
---

# Gradient descent

$$
w_{t+1}=w_t-\eta\nabla L(w_t)
$$

The gradient points toward steepest local increase.

We move in the opposite direction.

**Try:** step along the curve with different learning rates.

::right::

<Experiment kind="gradient" />

<!--
39:00–44:00 (5 min). Use loss (w-2)^2. Ask which direction the point should move from -2. Small eta slow, eta=0.5 reaches optimum in one step, eta=0.9 oscillates with shrinking amplitude, eta>1 diverges for this particular quadratic. Not universal thresholds. Connect to multidimensional w and backprop later.
-->

---

# Where does the gradient come from?

For one prediction $\hat y=wx+b$ and squared error:

$$
\frac{\partial L}{\partial w}=2(\hat y-y)x
\qquad
\frac{\partial L}{\partial b}=2(\hat y-y)
$$

The signs tell us how changing each parameter affects loss locally.

<v-click>

**Think:** if $x=0$, can this single example tell us anything about the slope $w$?

</v-click>

<v-click>

No: its slope gradient is zero, although the bias can still change.

</v-click>

<!--
44:00–46:00 (2 min). Optional derivative explanation: chain rule. Experts: minibatch gradients are estimates; mention stochastic gradient descent. This is for one sample, average over the batch for MSE.
-->

---
layout: two-cols
---

# The real test is unseen data

A model can memorize its training examples.

**Challenge:** compare a simple line with a high-degree polynomial.

Which one has the lower training error? Which predicts new examples better?

::right::

<Experiment kind="generalization" />

<!--
46:00–50:00 (4 min). Switch models and compare train/test MSE. Blue training points, orange held-out points. The demo uses constructed examples, not a general proof. Explain held-out test data, validation for choosing complexity and test data for final evaluation. Ask experts about leakage.
-->

---
layout: two-cols
---

# When a linear model fails

A linear classifier predicts based on

$$
w_1x_1+w_2x_2+b>0.
$$

Try separating the two colors using a straight line.

**Can you get 100% accuracy?**

::right::

<Experiment kind="xor" />

<!--
50:00–54:00 (4 min). Give participants a minute to try. XOR arrangement cannot be linearly separated; best possible accuracy is 75%. Show how adding feature x1*x2 separates classes by sign. Connect this to learned nonlinear representations, not just larger matrices.
-->

---

# Bridge to deep learning

A neuron combines what we already know:

$$
h=\sigma(Wx+b)
$$

Stack layers to learn useful representations.

<div class="mt-6 grid grid-cols-3 gap-3 text-center">
<div class="p-4 border rounded">Input<br/>$x$</div>
<div class="p-4 border rounded">Hidden features<br/>$h$</div>
<div class="p-4 border rounded">Prediction<br/>$\hat y$</div>
</div>

Without nonlinear activations, stacked affine layers remain affine.

**Next:** Anirban Ray — Deep Learning and Computer Vision.

<!--
54:00–57:00 (3 min). Ask why nonlinearity matters. Explain training still minimizes an objective, now with many parameters and chain rule. Avoid duplicating the next lecturer's architectures and backprop content.
-->

---

# Exit ticket

Explain to a partner in one sentence each:

1. What do weights represent?
2. Why do we need a loss function?
3. Why is lower training error not enough?

<v-click>

**Representation → Prediction → Loss → Optimization → Generalization**

</v-click>

[Slides and source](https://github.com/SushantGautam/ml-foundations)

<!--
57:00–60:00 (3 min). Invite one beginner and one experienced participant to explain. Answers: learned coefficients/features, quantify objective, unseen performance is the goal. Take a final question and hand off.
-->

---
layout: default
---

# Optional · continue exploring

- [3Blue1Brown: Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra)
- [Seeing Theory: probability and statistics](https://seeing-theory.brown.edu/)
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
- [R2D3: A Visual Introduction to ML](https://r2d3.us/visual-intro-to-machine-learning-part-1/)
- [Mathematics for Machine Learning](https://mml-book.github.io/)

**Pre-reading or post-lecture revision.** No additional material required to start.

<!--
Untimed reference slide. Assign selectively for learners who want more depth.
-->
