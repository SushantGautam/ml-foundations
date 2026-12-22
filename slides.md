---
theme: default
title: From Math to Machine Learning
info: ANAIS 2026 · Interactive foundations
colorSchema: light
transition: fade
presenter: dev
browserExporter: dev
mdc: true
fonts:
  sans: Inter
---

<div class="title-slide h-full flex items-center justify-between gap-10">
<div>

<div class="muted">ANAIS 2026 · Opening lecture</div>

# From Math to <br/>Machine Learning

<p class="big">What actually happens inside<br/>the models you use?</p>

<div class="author mt-8">
<img src="/sushant.webp" alt="Sushant Gautam" />
<div><b>Sushant Gautam</b><br/><a href="mailto:sushant@simula.no">sushant@simula.no</a> · <a href="https://sushant.no">sushant.no</a></div>
</div>

</div>
<div class="text-center">
<img src="/qr.svg" class="w-52 mx-auto" alt="QR code for the lecture" />

[ml-foundations.sushant.no](https://ml-foundations.sushant.no/)

<p class="muted">Follow along. Every experiment runs in your browser.</p>
</div>
</div>

<!--
00:00–01:00 (1 min). Welcome. Show of hands: used an ML library? wrote a training loop? derived a loss by hand? Promise: by the end everyone can read a training objective.
-->

---

# One question to carry through the hour

<div class="cols even">
<div>

Flats sold in an imaginary town:

| Area (m²) | Price (arbitrary units) |
|---:|---:|
| 40 | 82 |
| 60 | 118 |
| 80 | 163 |

</div>
<div>

<div class="try">

**Predict:** what should a 70 m² flat cost? Write it down, then compare with your neighbour.

</div>

<v-click>

Most people say about **140**. To get there you silently chose:

- a **representation** (area),
- a **rule** (roughly a straight line),
- a tolerance for **noise**,
- a belief that the next flat is **like these**.

</v-click>

</div>
</div>

<div class="takeaway"><span><b>Machine learning</b> makes each of these four choices explicit.</span><em>Next: the plan</em></div>

<!--
01:00–04:00 (3 min). Collect two different answers and ask which rule produced each. Many rules fit three points; assumptions decide. All data today are synthetic.
-->

---

# Five steps, one flat

<div class="cards" style="grid-template-columns:repeat(5,1fr);margin-top:36px">
<div class="card">

### 1 · Represent
A flat becomes a vector

</div>
<div class="card">

### 2 · Uncertainty
Prices are noisy

</div>
<div class="card">

### 3 · Learn
Fit a rule by minimising loss

</div>
<div class="card">

### 4 · Generalize
Predict unseen flats

</div>
<div class="card">

### 5 · Go nonlinear
When a line fails

</div>
</div>

$$
\theta^{*}=\arg\min_{\theta}\;\frac1n\sum_{i=1}^{n}\ell\big(f_\theta(\mathbf{x}_i),\,y_i\big)
$$

<p class="text-center muted">By the end you should be able to explain every symbol here.</p>

<div class="takeaway"><span>Much of modern AI is a <b>richer f</b> and a <b>different ℓ</b> in this line.</span><em>Next: what is x?</em></div>

<!--
04:00–05:00 (1 min). Do not explain the equation yet. Point out it returns at the end.
-->

---

<Step :n="1" />

# Data become vectors

<div class="cols">
<div>

$$
\mathbf{x}=\begin{pmatrix}\text{area}\\ \text{rooms}\end{pmatrix}=\begin{pmatrix}70\\2\end{pmatrix}\in\mathbb{R}^2
$$

The same idea holds for a $28\times28$ image ($\mathbb{R}^{784}$) or a token embedding (often thousands of dimensions).

<div class="try">

**Try:** drag the point. What does its length measure?

</div>

<p class="muted">Go deeper: in raw units, area dominates distance. That is why we standardise features.</p>

</div>
<Experiment kind="vector" />
</div>

<div class="takeaway"><span>A model never sees a flat. It sees <b>numbers you chose</b>.</span><em>Next: combine them</em></div>

<!--
05:00–08:00 (3 min). Ask what 784 numbers could describe. Stress that representation is a modelling decision. Plot uses generic coordinates.
-->

---

<Step :n="1" />

# A prediction is a dot product

<div class="cols">
<div>

$$
\hat y=\mathbf{w}^{\top}\mathbf{x}+b=\sum_j w_jx_j+b
$$

Weights say how much each feature counts, and in which direction.

$$
\mathbf{w}^{\top}\mathbf{x}=\lVert\mathbf{w}\rVert\,\lVert\mathbf{x}\rVert\cos\theta
$$

<div class="try">

**Predict:** when is the dot product zero? Negative? Then drag to check.

</div>

</div>
<Experiment kind="dot" />
</div>

<div class="takeaway"><span>Dot products measure <b>alignment</b>: the core of neurons and of attention.</span><em>Next: many at once</em></div>

<!--
08:00–11:00 (3 min). Perpendicular: zero. Opposing: negative. Unnormalised dot product also grows with length; cosine removes that.
-->

---

<Step :n="1" />

# A matrix does many at once

<div class="cols">
<div>

Stack $n$ flats as rows of $X\in\mathbb{R}^{n\times d}$:

$$
\hat{\mathbf{y}}=X\mathbf{w}+b\mathbf{1}
$$

A matrix also **transforms space**: $\mathbf{z}=A\mathbf{x}$.

<div class="try">

**Try:** set y stretch and shear to 0. What information is lost?

</div>

<p class="muted">Go deeper: that collapse is a drop in rank.</p>

</div>
<Experiment kind="matrix" />
</div>

<div class="takeaway"><span>A layer of a network is <b>a matrix applied to vectors</b>.</span><em>Next: check shapes</em></div>

<!--
11:00–14:00 (3 min). Predict before moving sliders. Columns of A are the images of the basis vectors.
-->

---

<Step :n="1" />

# Checkpoint: follow the shapes

<p class="big">100 flats, 3 features each.</p>

<div class="cards">
<div class="card">

### A
What is the shape of $X$?

<v-click at="1">

$100\times3$

</v-click>
</div>
<div class="card">

### B
What is the shape of $X\mathbf{w}$?

<v-click at="2">

$100$: one prediction per flat

</v-click>
</div>
<div class="card">

### C
Predict price **and** rent. Shape of $W$?

<v-click at="3">

$3\times2$, so $XW$ is $100\times2$

</v-click>
</div>
</div>

<div class="takeaway"><span>If the shapes are right, you are <b>halfway to the code</b>.</span><em>Next: why predictions miss</em></div>

<!--
14:00–15:00 (1 min). Pairs, 20 seconds. Then reveal one at a time.
-->

---

<Step :n="2" />

# Real prices are noisy

<div class="cols">
<div>

Two identical-looking flats sell for different prices. We model

$$
Y=f(x)+\varepsilon,\qquad \varepsilon\sim\mathcal{N}(0,\sigma^2)
$$

$Y$ is a **random variable**. For each $x$ there is a **distribution** of prices, $p(y\mid x)$.

<div class="try">

**Try:** raise σ. Can any line now pass through every point? Should it?

</div>

</div>
<Experiment kind="noise" />
</div>

<div class="takeaway"><span>The goal is the <b>pattern</b>, not the noise around it.</span><em>Next: summarising randomness</em></div>

<!--
15:00–18:00 (3 min). Even the true rule has error about sigma squared: irreducible noise. Remember this for overfitting.
-->

---

<Step :n="2" />

# Averages settle as data grow

<div class="cols">
<div>

$$
\mathbb{E}[X]=\sum_x x\,P(x)
$$

$$
\mathrm{Var}(X)=\mathbb{E}\big[(X-\mathbb{E}[X])^2\big]
$$

The sample average estimates the expectation. For a coin, its standard deviation is $\sqrt{p(1-p)/n}$.

<div class="try">

**Predict:** which varies more, 10 flips or 1000?

</div>

</div>
<Experiment kind="coin" />
</div>

<div class="takeaway"><span>A training loss is a <b>sample average</b> standing in for an expectation.</span><em>Next: using information</em></div>

<!--
18:00–21:00 (3 min). Run 10 flips several times with reset, then 1000. Convergence is not monotonic. Ten times more data gives about three times less spread.
-->

---

<Step :n="2" />

# Conditioning: zoom into a subgroup

10,000 people. A condition affects 1%. A test catches 90% of cases and wrongly flags 5% of healthy people.

| | Test + | Test − | Total |
|---|---:|---:|---:|
| Has condition | 90 | 10 | 100 |
| Healthy | 495 | 9,405 | 9,900 |
| Total | 585 | 9,415 | 10,000 |

$$
P(A\mid B)=\frac{P(A,B)}{P(B)}\qquad P(+\mid\text{condition})=\frac{90}{100}
$$

<div class="try">

**Vote:** you test positive. Is your chance of having the condition about 90%, 50% or 15%?

</div>

<div class="takeaway"><span><i>P(A | B)</i> and <i>P(B | A)</i> are <b>different questions</b>.</span><em>Next: flip the condition</em></div>

<!--
21:00–23:00 (2 min). Take the vote before the next slide. Hypothetical example, not clinical advice.
-->

---

<Step :n="2" />

# Bayes: evidence updates belief

<div class="cols">
<div>

$$
\underbrace{P(A\mid B)}_{\text{posterior}}=\frac{\overbrace{P(B\mid A)}^{\text{likelihood}}\;\overbrace{P(A)}^{\text{prior}}}{P(B)}
$$

<v-click>

$$
P(\text{condition}\mid +)=\frac{90}{585}\approx 15\%
$$

</v-click>

<div class="try">

**Try:** move prevalence. Same test, very different answer.

</div>

<p class="muted">ML link: a classifier trained where a class is common can mislead where it is rare.</p>

</div>
<Experiment kind="bayes" />
</div>

<div class="takeaway"><span>The <b>base rate</b> matters as much as the evidence.</span><em>Next: probability gives us loss</em></div>

<!--
23:00–27:00 (4 min). Read off the table: 90 of 585 positives. Likelihood is P(evidence given hypothesis), not the reverse.
-->

---

<Step :n="2" />

# Where loss functions come from

Choose parameters that make the observed data **most probable**:

$$
\max_\theta \prod_{i=1}^{n}p_\theta(y_i\mid\mathbf{x}_i)\;\;\Longleftrightarrow\;\;\min_\theta \sum_{i=1}^{n}-\log p_\theta(y_i\mid\mathbf{x}_i)
$$

<div class="cards" style="grid-template-columns:1fr 1fr">
<div class="card">

### Gaussian noise → squared error
$-\log p=\dfrac{(y-\hat y)^2}{2\sigma^2}+\text{const}$

<p class="muted">Predicting a price</p>

</div>
<div class="card">

### Yes/no outcome → cross-entropy
$-\log p=-y\log\hat p-(1-y)\log(1-\hat p)$

<p class="muted">Will it sell this month?</p>

</div>
</div>

<div class="takeaway"><span>A loss is an <b>assumption about noise</b>, written as a penalty.</span><em>Next: minimise it</em></div>

<!--
27:00–29:00 (2 min). This is the bridge of the lecture. Assumes independent examples; the log turns the product into a sum. Fixed sigma. Language models minimise cross-entropy over the next token.
-->

---

<Step :n="3" />

# Learning is optimisation

<div class="cards" style="margin-top:24px">
<div class="card">

### Model
$\hat y=f_\theta(\mathbf{x})$

<p class="muted">Which rules are allowed? Here θ = (w, b).</p>

</div>
<div class="card">

### Loss
$\ell(\hat y,y)$

<p class="muted">How bad is one mistake?</p>

</div>
<div class="card">

### Optimiser
$\theta\leftarrow\theta-\eta\nabla L$

<p class="muted">How do we find better θ?</p>

</div>
</div>

$$
L(\theta)=\frac1n\sum_{i=1}^{n}\ell\big(f_\theta(\mathbf{x}_i),y_i\big)
$$

**Regression** predicts a number. **Classification** predicts a category. **Self-supervised** learning takes its targets from the data itself.

<div class="takeaway"><span>Training = <b>searching θ</b> to make L small.</span><em>Next: be the optimiser</em></div>

<!--
29:00–31:00 (2 min). Map spam filtering and price prediction onto the three cards. Reinforcement learning uses reward feedback and comes later in the school.
-->

---

<Step :n="3" />

# You are the optimiser

<div class="cols">
<div>

$$
\hat y=wx+b
$$

$x$: area in units of 10 m². $y$: price in units of 10.

$$
L(w,b)=\frac1n\sum_i (y_i-wx_i-b)^2
$$

<div class="try">

**Challenge:** get the MSE below 0.1. What price do you now give a 70 m² flat?

</div>

<p class="muted">Squares stop positive and negative errors cancelling, and punish large misses more.</p>

</div>
<Experiment kind="regression" />
</div>

<div class="takeaway"><span>Best fit is about <b>w ≈ 2.04, b ≈ −0.12</b>, so 70 m² ≈ 141.</span><em>Next: stop guessing</em></div>

<!--
31:00–35:00 (4 min). Let people adjust before showing the takeaway numbers aloud. Closes the opening challenge. Go deeper: normal equations solve this exactly; why iterate? Because most models have no closed form.
-->

---

<Step :n="3" />

# The gradient says which way

For one example, with $\hat y=wx+b$ and $\ell=(\hat y-y)^2$, the chain rule gives

$$
\frac{\partial\ell}{\partial w}=2(\hat y-y)\,x\qquad\frac{\partial\ell}{\partial b}=2(\hat y-y)
$$

<div class="cards">
<div class="card">

### Error
Bigger miss, bigger push

</div>
<div class="card">

### Sign
Tells whether to raise or lower

</div>
<div class="card">

### Input
A weight moves only if its feature is active

</div>
</div>

<div class="try">

**Think:** if $x=0$, what can this example teach us about $w$?

</div>

<v-click>

Nothing: its slope gradient is zero. The bias can still change.

</v-click>

<div class="takeaway"><span>The gradient ∇L points <b>uphill</b>, so we step the other way.</span><em>Next: take the steps</em></div>

<!--
35:00–37:00 (2 min). Backpropagation is this chain rule organised efficiently; Anirban covers it in detail.
-->

---

<Step :n="3" />

# Gradient descent

<div class="cols">
<div>

$$
\theta_{t+1}=\theta_t-\eta\,\nabla L(\theta_t)
$$

A simplified slope-only loss, $L(w)=(w-2)^2$: the best slope is again near 2.

<div class="try">

**Predict, then try:** η = 0.05, 0.5, 0.9 and 1.1.

</div>

<v-click>

Slow, one jump, oscillating, diverging. These thresholds belong to this curve only.

</v-click>

</div>
<Experiment kind="gradient" />
</div>

<div class="takeaway"><span>The <b>learning rate</b> can matter as much as the direction.</span><em>Next: when data are huge</em></div>

<!--
37:00–41:00 (4 min). Ask which way the point moves from -2. Toy curve, not the exact MSE of the flats.
-->

---

<Step :n="3" />

# Stochastic gradient descent

With millions of examples, one exact gradient is expensive. Use a random **mini-batch** $B$:

$$
\nabla L(\theta)\approx\frac1{|B|}\sum_{i\in B}\nabla\ell_i(\theta)
$$

<div class="cards">
<div class="card">

### Sample
Draw a batch, for example 32 to 1024 examples

</div>
<div class="card">

### Step
Predict, compute loss, take the gradient, update

</div>
<div class="card">

### Repeat
One pass over all data is an **epoch**

</div>
</div>

It is the coin again: a batch average is a noisy but unbiased estimate, and its spread shrinks like $1/\sqrt{|B|}$.

<div class="takeaway"><span>This loop, with refinements, <b>trains today's large models</b>.</span><em>Next: is low loss enough?</em></div>

<!--
41:00–44:00 (3 min). Assumes uniform sampling. Momentum, Adam and initialisation are refinements; leave details to later sessions.
-->

---

<Step :n="4" />

# The real test is unseen data

<div class="cols">
<div>

We minimise the **training** loss, but we care about

$$
R(\theta)=\mathbb{E}_{(\mathbf{x},y)}\big[\ell(f_\theta(\mathbf{x}),y)\big]
$$

<div class="try">

**Predict:** line or degree-4 polynomial. Which wins on training data? Which on new data?

</div>

<p class="muted">The polynomial passes through all five training points. It has fitted the noise.</p>

</div>
<Experiment kind="generalization" />
</div>

<div class="takeaway"><span>Zero training error can mean <b>memorised</b>, not learned.</span><em>Next: how to tell</em></div>

<!--
44:00–47:00 (3 min). Constructed example, not a general proof. Go deeper: very large networks can interpolate and still generalise; simple capacity counting is not the whole story.
-->

---

<Step :n="4" />

# Keep yourself honest

<div class="cards" style="margin-top:28px">
<div class="card">

### Train
Fit the parameters θ

</div>
<div class="card">

### Validation
Choose degree, η, architecture

</div>
<div class="card">

### Test
Report once, at the end

</div>
</div>

**When it overfits:** get more data, simplify the model, regularise, or stop early.

$$
L(\theta)+\lambda\lVert\theta\rVert^2
$$

<div class="try">

**Spot the leak:** you standardise features using all the data, then split. What went wrong?

</div>

<v-click>

The test set influenced training. Compute the statistics on training data only.

</v-click>

<div class="takeaway"><span>A test score is only meaningful if the test set was <b>never used to decide</b>.</span><em>Next: beyond lines</em></div>

<!--
47:00–49:00 (2 min). Also mention distribution shift, linking back to base rates.
-->

---

<Step :n="5" />

# From a score to a probability

<div class="cols">
<div>

Will a flat sell this month? Squash the linear score into $(0,1)$:

$$
\hat p=\sigma(\mathbf{w}^{\top}\mathbf{x}+b),\quad\sigma(z)=\frac1{1+e^{-z}}
$$

Train with cross-entropy, by gradient descent.

<div class="try">

**Try:** find the lowest loss. Then make the weight large. What happens to the confident mistakes?

</div>

</div>
<Experiment kind="sigmoid" />
</div>

<div class="takeaway"><span>Logistic regression = <b>dot product + sigmoid + cross-entropy</b>.</span><em>Next: its limit</em></div>

<!--
49:00–52:00 (3 min). Confident wrong answers cost a lot. A sigmoid output is not automatically well calibrated. Its decision boundary is still linear.
-->

---

<Step :n="5" />

# A single line cannot solve XOR

<div class="cols">
<div>

Positive when both inputs have the **same sign**.

A linear classifier only asks

$$
w_1x_1+w_2x_2+b>0
$$

<div class="try">

**Challenge:** reach 100% accuracy.

</div>

<v-click>

Impossible: the best is 75%. We need a better **representation**.

</v-click>

</div>
<Experiment kind="xor" />
</div>

<div class="takeaway"><span>More training cannot fix a model that <b>cannot express</b> the answer.</span><em>Next: learn the features</em></div>

<!--
52:00–54:00 (2 min). Ask for a hand-made feature. x1*x2 works. Could the model find a feature by itself?
-->

---

<Step :n="5" />

# A hidden layer bends the space

<div class="cols">
<div>

$$
\mathbf{h}=\mathrm{ReLU}(W\mathbf{x}),\quad W=\begin{pmatrix}1&1\\-1&-1\end{pmatrix}
$$

$$
\hat y=h_1+h_2-1,\qquad\mathrm{ReLU}(z)=\max(0,z)
$$

<div class="try">

**Try:** switch to hidden space. Why is one line now enough?

</div>

This is a **multilayer perceptron (MLP)**. Here I chose $W$ by hand. Training **learns** it by gradient descent.

</div>
<Experiment kind="mlp" />
</div>

<div class="takeaway"><span>Layers learn a representation in which the problem becomes <b>easy</b>.</span><em>Next: put it together</em></div>

<!--
54:00–57:00 (3 min). Check (1,1): h=(2,0), y=1. Check (1,-1): h=(0,0), y=-1. Without the nonlinearity, stacked layers collapse to one linear map.
-->

---

# The whole hour in one line

$$
\theta^{*}=\arg\min_{\theta}\;\frac1n\sum_{i=1}^{n}\ell\big(f_\theta(\mathbf{x}_i),\,y_i\big)
$$

| Symbol | Meaning | Where we met it |
|---|---|---|
| $\mathbf{x}_i$ | Data as vectors | Represent |
| $\ell$ | Negative log-probability | Uncertainty |
| $\arg\min_\theta$ | Gradient descent | Learn |
| $\frac1n\sum$ | Stand-in for unseen data | Generalize |
| $f_\theta$ | Line, logistic model or MLP | Go nonlinear |

<div class="takeaway"><span><b>Next talk:</b> Anirban Ray on deep learning and computer vision: backpropagation, deeper networks, CNNs.</span><em>One last check</em></div>

<!--
57:00–58:00 (1 min). Walk the table top to bottom.
-->

---

# Exit ticket

<p class="big">Explain to your neighbour, one sentence each:</p>

<div class="cards">
<div class="card">

### 1
Why is squared error a reasonable loss?

<v-click at="1">

It is the negative log-likelihood under Gaussian noise.

</v-click>
</div>
<div class="card">

### 2
Why is low training loss not enough?

<v-click at="2">

We care about unseen data, and noise can be memorised.

</v-click>
</div>
<div class="card">

### 3
Why do networks need nonlinearities?

<v-click at="3">

Otherwise all layers collapse into one linear map.

</v-click>
</div>
</div>

<p class="text-center big mt-8">Questions?</p>

<div class="author center">
<img src="/sushant.webp" alt="Sushant Gautam" />
<div><b>Sushant Gautam</b><br/><a href="mailto:sushant@simula.no">sushant@simula.no</a> · <a href="https://sushant.no">sushant.no</a></div>
</div>

<div class="takeaway"><span>Slides: <a href="https://ml-foundations.sushant.no/">ml-foundations.sushant.no</a></span><em>Thank you</em></div>

<!--
58:00–60:00 (2 min). Invite one beginner and one experienced participant.
-->

---

# Go further

| Topic | Resource |
|---|---|
| Linear algebra | [3Blue1Brown: Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra) |
| Probability | [Seeing Theory](https://seeing-theory.brown.edu/) |
| ML fundamentals | [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) |
| Visual intuition | [R2D3: A Visual Introduction to ML](https://r2d3.us/visual-intro-to-machine-learning-part-1/) |
| The mathematics, in full | [Mathematics for Machine Learning](https://mml-book.github.io/) |

<!--
Untimed reference slide. Also usable as pre-reading.
-->
