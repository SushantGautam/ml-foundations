---
theme: default
title: From Math to Machine Learning
titleTemplate: '%s'
author: Sushant Gautam
keywords: machine learning, neural networks, gradient descent, loss function, Bayes theorem, overfitting, lecture, ANAIS 2026
seoMeta:
  ogTitle: "From Math to Machine Learning | ANAIS 2026 lecture by Sushant Gautam"
  ogDescription: "Interactive machine learning foundations lecture by Sushant Gautam (ANAIS 2026): data as vectors, probability and Bayes, gradient descent, loss functions, overfitting and neural networks."
  ogImage: https://ml-foundations.sushant.no/og-image.png
  ogUrl: https://ml-foundations.sushant.no/
  twitterCard: summary_large_image
  twitterTitle: "From Math to Machine Learning | ANAIS 2026 lecture by Sushant Gautam"
  twitterDescription: "Interactive machine learning foundations lecture by Sushant Gautam (ANAIS 2026): data as vectors, probability and Bayes, gradient descent, loss functions, overfitting and neural networks."
  twitterImage: https://ml-foundations.sushant.no/og-image.png
favicon: /favicon.svg
info: ANAIS 2026 · Interactive foundations
colorSchema: light
transition: fade
presenter: dev
browserExporter: true
clicks: 3
mdc: true
fonts:
  sans: Inter
---

<div class="title-slide h-full flex items-center justify-between gap-10">
<div>

<a class="event" href="https://www.anais.naamii.org.np/" target="_blank"><img src="/anais.png" alt="ANAIS 2026: 7th Annual Nepal AI School" /></a>

# From Math to <br/>Machine Learning

<p class="big">What actually happens inside<br/>the models you use?</p>

<div class="author mt-8">
<img src="/sushant.webp" alt="Sushant Gautam" />
<div><b>Sushant Gautam</b> <a class="li" href="https://www.linkedin.com/in/esushant" target="_blank" aria-label="Sushant Gautam on LinkedIn" title="Connect on LinkedIn"><svg viewBox="0 0 24 24"><rect width="24" height="24" rx="4" fill="#0a66c2"/><path fill="#fff" d="M5 9.5h3V19H5zM6.5 5a1.75 1.75 0 1 1 0 3.5 1.75 1.75 0 0 1 0-3.5zM10.3 9.5h2.9v1.3c.5-.9 1.6-1.6 3-1.6 2.4 0 3.1 1.5 3.1 4V19h-3v-5.2c0-1.3-.3-2.2-1.5-2.2-1.4 0-1.6 1-1.6 2.3V19h-2.9z"/></svg></a><br/><a href="https://www.simulamet.no/research/research-departments/ai-safety" target="_blank">Department of AI Safety</a><br/><a href="mailto:sushant@simula.no">sushant@simula.no</a> · <a href="https://sushant.no">sushant.no</a></div>
</div>
<a class="org" href="https://www.simulamet.no/research/research-departments/ai-safety" target="_blank"><img src="/simulamet.png" alt="SimulaMet" /></a>

</div>
<div v-if="$clicks === 0" class="muted place">Kathmandu World School (KWS)<br>Suryabinayak, Bhaktapur, Nepal</div>
<div v-if="$clicks === 0" class="muted venue">28 December 2026</div>
<img v-if="$clicks > 0" src="/qr.svg" class="cover-qr-mini" alt="QR code for the lecture" />
<div v-if="$clicks === 1" class="cover-code">
<p><b>1 · Use a library</b></p>

```python
from sklearn.datasets import load_diabetes
from sklearn.linear_model import LinearRegression

X, y = load_diabetes(return_X_y=True)

model = LinearRegression().fit(X, y)
model.predict(X[:3])
```

</div>
<div v-if="$clicks === 2" class="cover-code">
<p><b>2 · Write the training loop</b></p>

```python
X = torch.tensor(X).float()             # same data
y = torch.tensor(y).float()

model = nn.Linear(10, 1)
opt = torch.optim.Adam(model.parameters(), lr=0.5)

for epoch in range(500):
    y_hat = model(X).squeeze()          # forward
    loss = F.mse_loss(y_hat, y)
    opt.zero_grad()
    loss.backward()                     # gradients
    opt.step()                          # update
```

</div>
<div v-if="$clicks === 3" class="cover-code">
<p><b>3 · Write your own loss</b></p>

```python
def my_loss(y_hat, y):
    error = y_hat - y
    # guessing too low costs twice as much
    weight = torch.where(error < 0, 2.0, 1.0)
    return (weight * error**2).mean()

for epoch in range(500):
    y_hat = model(X).squeeze()          # forward
    loss = my_loss(y_hat, y)            # changed
    opt.zero_grad()
    loss.backward()                     # gradients
    opt.step()                          # update
```

</div>
<div v-if="$clicks === 0" class="text-center">
<img src="/qr.svg" class="w-52 mx-auto" alt="QR code for the lecture" />

[ml-foundations.sushant.no](https://ml-foundations.sushant.no/)
</div>
</div>

<!--
**00:00 to 01:21** · 133 words · 20 s activity

Namaste, and good morning. Welcome to the Annual Nepal AI School. I am Sushant Gautam, and I have the pleasure of opening the lectures.

[Ask for hands. Click.] Raise your hand if you have used a machine learning library. [Click.] Keep it up if you have written a training loop yourself. [Click.] Keep it up if you have written your own loss function.

[Pause.] Good. We have the whole range here, and this hour is for all of you. If you are new, you will not be left behind. If you are experienced, I hope you will see why the pieces you already use fit together.

My promise is simple. By the end of this hour, you will be able to read the one equation that describes how most models are trained, and know what every symbol in it means.
-->

---

# One question to carry through the hour

<div class="terms"><span>supervised learning</span><span>regression</span></div>

<div class="cols even">
<div>

Motorbike rides in Kathmandu:

| Distance (km) | Fare (NPR) |
|---:|---:|
| 2 | 100 |
| 4 | 150 |
| 6 | 200 |

<v-click at="1">
<br>
<img src="/fare-line.svg" class="w-full" alt="Graph of fare against distance: the three rides lie on a straight line, and a 7 km ride reads as NPR 225" />

</v-click>

</div>
<div>

<div class="try">

**Predict:** what should a 7 km ride cost? <br>
Think in your head, then compare with your neighbour.

</div>

<v-click at="1">
<br>

**225**: 2 more km adds NPR 50, so 1 km adds 25. 

<br>
You silently chose:

- a **representation** (distance),
- a **rule** (roughly a straight line),
- to ignore rain and traffic (**noise**),
- a belief that the next ride is **like these**.

<p class="muted">A fare is a number: <b>regression</b>.<br>Accept or not, or bike, taxi, bus: <b>classification</b>.</p>

</v-click>

</div>
</div>

<div class="takeaway" :style="{ visibility: $clicks >= 1 ? 'visible' : 'hidden' }"><span><b>Machine learning</b> makes each of these four choices explicit.</span><em>Next: the plan</em></div>

<!--
**01:21 to 03:32** · 153 words · 60 s activity

Let us start with something you have done many times: a motorbike ride in Kathmandu.

Here are three rides: two kilometres for one hundred rupees, four for one hundred and fifty, six for two hundred.

What should a seven kilometre ride cost? No phones. Think, then compare with your neighbour.

[Wait about 30 seconds. Take two or three answers. Ask one person how they got it. Then click.]

Most of you will say two hundred and twenty-five: each extra kilometre adds twenty-five rupees. [Point at the graph.] The three rides sit on one straight line, and at seven kilometres it reads 225.

But look at what you did. You decided distance is what matters. You assumed a straight line. You ignored small ups and downs from traffic or rain. And you believed the next ride behaves like the earlier ones.

You chose all this silently. Machine learning makes these choices explicit and lets a computer find the numbers. Predicting a number is called regression. Learning from examples with the right answers is called supervised learning.
-->

---

# Five steps, one ride

<div class="terms"><span>model</span><span>parameters</span></div>

<div class="five">

<div class="cards steps" style="grid-template-columns:repeat(5,1fr);margin-top:20px">
<div class="card">

### 1 · Represent
${\color{#2563eb}\mathbf{x}_i}$

Features become a vector

</div>
<div class="card">

### 2 · Uncertainty
${\color{#ea580c}y_i},\;{\color{#ea580c}\ell}$

Real fares are noisy

</div>
<div class="card">

### 3 · Learn
${\color{#059669}f_\theta},\;{\color{#059669}\arg\min_\theta}$

Fit a rule <i>f</i>

</div>
<div class="card">

### 4 · Generalise
${\color{#7c3aed}\frac1n\sum}$

Average, to predict new rides

</div>
<div class="card">

### 5 · Go nonlinear
${\color{#059669}f_\theta}$

A richer <i>f</i> when a line fails

</div>
</div>

<p class="text-center">One equation holds all five steps:</p>

$$
{\color{#059669}\theta^{*}=\arg\min_{\theta}}\;{\color{#7c3aed}\frac1n\sum_{i=1}^{n}}{\color{#ea580c}\ell}\big({\color{#059669}f_\theta}\big({\color{#2563eb}\mathbf{x}_i}\big),\,{\color{#ea580c}y_i}\big)
$$

<div class="legend">

- $\mathbf{x}_i$: features of ride $i$, e.g. $(7,20,1,18,1,0)$
- $y_i$: real fare paid, e.g. NPR 230
- $f_\theta$: our rule; for the line, $\theta=(w,b)=(25,50)$
- $\ell$: loss, how bad one guess is
- $\frac1n\sum$: average over all $n$ rides
- $\arg\min_\theta$: pick the $\theta$ with the smallest average

</div>

</div>

<div class="takeaway"><span>Much of modern AI is a <b>richer f</b> and a <b>different ℓ</b>.</span><em>Next: what is x?</em></div>

<!--
**03:32 to 04:47** · 129 words · 15 s activity

We will take five steps with this one ride and build one equation, piece by piece. Do not memorise it yet.

x i is one ride written as numbers: distance, time, passengers, hour, rain, weekend. Each is a feature; together they form a vector.

y i is the real fare paid. Real fares are noisy. The loss, ℓ, says how bad one guess is; we define it in step two.

f is our rule. Its adjustable numbers are theta: for our line, twenty-five and fifty. With the rule we can guess. Later we make f more powerful.

One ride is not enough, so we average over all rides, our best stand-in for rides not yet seen.

Finally, arg min: find the theta that makes this average smallest. That is learning.
-->

---

<Step :n="1" />

# Data become vectors

<div class="terms"><span>feature</span><span>feature vector</span><span>feature selection</span></div>

<div class="cols">
<div>

A **vector** is just an ordered list of numbers.

$$
\mathbf{x}=(x_1,\;x_2)=(7,\;20)
$$

<div class="legend">

- $x_1=7$: distance in km
- $x_2=20$: time in minutes

</div>
<br> 

<div class="example">

**More features, longer list:** <br>
5 km, 40 min, 2 passengers, 6 pm, rain, weekday

$\mathbf{x}=(5,\;40,\;2,\;18,\;1,\;0)$: **6 dimensions**. <br>
You cannot picture it. The computer does not need to.

</div>
<div class="example fsel">

**Feature selection:** which would you keep for the fare?
<v-click>

✅ distance, time, surge hour: **useful**<br>
❌ rider's shirt colour: **noise**<br>
⚠️ amount you finally paid: **leaks the answer**

</v-click>

</div>


</div>
<Experiment kind="vector" />
</div>

<div class="takeaway"><span>A model sees only <b>numbers you chose</b>. What you leave out, it cannot learn.</span><em>Next: pictures</em></div>

<!--
**04:47 to 06:28** · 132 words · 40 s activity

Step one. A computer only handles numbers, so we turn the ride into an ordered list of numbers: a vector. Here, seven kilometres and twenty minutes.

[Drag the point.] The vector changes as the point moves. Where is a five kilometre, thirty minute ride? [Wait.] Five and thirty.

Add passengers, hour, rain and weekend, and we have six numbers. Nobody can picture six directions, and nobody needs to.

And we chose which numbers to include. If surge pricing depends on the hour and we leave it out, no model can learn it.

This is feature selection. Which would you keep? [Let them answer. Click.] Distance, time and surge hour are useful. Shirt colour is noise: something false to memorise. The amount finally paid looks perfect, but you do not know it when asking for a price. That is data leakage.
-->

---

<Step :n="1" />

# Images are also vectors

<div class="terms"><span>pixel</span><span>flattening</span></div>

<img src="/image-vector.svg" class="w-full" alt="A drawing of the digit 1, the same digit as a 7 by 7 grid of zeros and ones, and the grid flattened into a row of 49 numbers" />

<p class="text-center">Grey photos use values from 0 to 255. Colour photos have <b>three grids</b>: red, green and blue.</p>

<div class="takeaway"><span>The computer does not see a “1”. It sees <b>49 numbers</b>.</span><em>Next: back to our ride</em></div>

<!--
**06:28 to 07:32** · 96 words · 20 s activity

Is this only for tables? No. You see the digit one. The computer sees a grid of pixels: one where there is ink, zero where blank. Seven by seven gives 49 numbers.

Put row after row. [Point along the bottom strip.] We have flattened the grid into a vector with 49 entries, the same kind of object as our ride.

Real photos store brightness from 0 to 255, and colour photos have three such grids. A modest one is about 150 thousand numbers. Flattening forgets which pixels were neighbours. Keep that in mind until the end. Now back to our ride.
-->

---

<Step :n="1" />

# A prediction is a dot product

<div class="terms"><span>linear model</span><span>weights</span><span>bias</span></div>

<div class="cols">
<div>

We give **each feature ($x_i$) its own weight ($w_i$)**:

$$
\hat y=w_1x_1+w_2x_2+ ...+b=\mathbf{w}\cdot\mathbf{x}+b
$$

This is a **linear model**: a shape *we choose*. 

$\mathbf{w}\cdot\mathbf{x}$ is the **dot product**:<br>multiply matching entries, add.

<div class="legend">

- $\hat y$ (“y-hat”): predicted fare
- $\mathbf{x}$: features of the ride
- $\mathbf{w}$: weights, how much each feature counts
- $b$: bias (intercept)

</div>
<br>
<div class="example">

**Example:** we use two features, distance and time

If $\mathbf{x}=(7,\,20)$, $\mathbf{w}=(25,\,0.5)$ and $b=40$

$\hat y=25{\times}7+0.5{\times}20+40$ = **NPR 225**.

</div>


</div>
<div>
<Experiment kind="dot" />
</div>
</div>

<div class="takeaway"><span>A dot product is large when two arrows are <b>long and point the same way</b>.</span><em>Next: many at once</em></div>

<!--
**07:32 to 09:15** · 137 words · 40 s activity

How do we turn numbers into a price? Multiply each feature by a weight, add them up, and add a starting value called the bias. The weight says how much a feature counts.

Say twenty-five rupees per kilometre, half a rupee per minute, and a base of forty. That gives 175, plus 10, plus 40: 225 rupees, the same as our guess. I chose these weights by hand. The question of this hour is how to find good ones from data.

This multiply and add is a dot product, and a model built this way is a linear model. Blue is the weights, orange is the ride. [Drag both arrows.] Pointing the same way, the result is large and positive; at a right angle, zero; opposite, negative. The same operation is at the heart of attention in large language models.
-->

---

<Step :n="1" />

# Matrices: many predictions at once

<div class="terms"><span>design matrix</span><span>vectorisation</span></div>

<div class="merge">

Three passengers ask for a price at once, with six features each.<br>
Features: distance, time, passengers, hour, rain, weekend. One ride: $\hat y=\mathbf{w}\cdot\mathbf{x}+b=\sum_{j=1}^{6}w_jx_j+b$

$$
\begin{aligned}
{\color{#2563eb}\text{ride 1:}}&\;25{\times}7+0.5{\times}20+10{\times}1+0{\times}18+30{\times}1+20{\times}0+40={\color{#2563eb}265}\\[4pt]
{\color{#ea580c}\text{ride 2:}}&\;25{\times}4+0.5{\times}10+10{\times}1+0{\times}9+30{\times}0+20{\times}0+40={\color{#ea580c}155}\\[4pt]
{\color{#059669}\text{ride 3:}}&\;25{\times}2+0.5{\times}10+10{\times}2+0{\times}14+30{\times}0+20{\times}1+40={\color{#059669}135}
\end{aligned}
$$

<p>Stack the rides, <b>one row per ride</b>. A table of numbers is a <b>matrix</b>.</p>

$$
\underbrace{\begin{pmatrix}{\color{#2563eb}7}&{\color{#2563eb}20}&{\color{#2563eb}1}&{\color{#2563eb}18}&{\color{#2563eb}1}&{\color{#2563eb}0}\\{\color{#ea580c}4}&{\color{#ea580c}10}&{\color{#ea580c}1}&{\color{#ea580c}9}&{\color{#ea580c}0}&{\color{#ea580c}0}\\{\color{#059669}2}&{\color{#059669}10}&{\color{#059669}2}&{\color{#059669}14}&{\color{#059669}0}&{\color{#059669}1}\end{pmatrix}}_{X:\;3\times6}
\underbrace{\begin{pmatrix}25\\0.5\\10\\0\\30\\20\end{pmatrix}}_{\mathbf{w}:\;6\times1}
+\;40\;=\;
\underbrace{\begin{pmatrix}{\color{#2563eb}265}\\{\color{#ea580c}155}\\{\color{#059669}135}\end{pmatrix}}_{\hat{\mathbf{y}}:\;3\times1}
$$

<div class="text-center">

Row · weights = one price. **Shapes:** $(3\times\mathbf{6})(\mathbf{6}\times1)\rightarrow3\times1$, the inner numbers match.

</div>

<div class="text-center big">

**What about a million rides?** $X$ just gets a million rows. Same formula: $\hat{\mathbf{y}}=X\mathbf{w}+b$

</div>

</div>


<div class="takeaway"><span>A network layer is <b>a matrix applied to vectors</b>.</span><em>Next: why predictions miss</em></div>

<!--
**09:15 to 10:40** · 141 words · 20 s activity

More features work the same way. With all six, we multiply each pair, add, and add the bias. Now three passengers ask at once. We could write three long sums, but the weights are the same every time. With a million rides, nobody wants a million lines.

Stack the rides into a table, one row per ride: a matrix. Multiply by the weight vector. Each row gives one price: 265, 155 and 135.

Check the shapes. Three by six, times six weights, gives three numbers. The inner numbers must match; this alone fixes many code errors.

A million rides or a thousand features, the formula stays this short. This is called vectorisation, X is the design matrix, and a graphics processor runs it in parallel. A neural network layer is exactly this, plus a simple bend we meet near the end.
-->

---

<Step :n="2" />

# Noise: same ride, different fare

<div class="terms"><span>noise</span><span>random variable</span></div>

<div class="cols">
<div>

Same trip, different fare on different days.

$$
Y=f(x)+\varepsilon
$$

<div class="legend">

- $x$: distance
- $f(x)$: the underlying pattern
- $\varepsilon$: random noise (traffic, rain, demand)
- $Y$: the fare we observe, a **random variable**
- $\sigma$: standard deviation of the noise

</div>

<div class="example">

**Example:** for 4 km the pattern says NPR 150. <br>Actual fares: 142, 163, 148.<br>Noise is often assumed **bell-shaped** (Gaussian).

</div>

<div class="try">

**Try:** increase $\sigma$. Can one line still pass through every dot?

</div>

</div>
<Experiment kind="noise" />
</div>

<div class="takeaway"><span>The goal is the <b>pattern</b>, not the noise around it.</span><em>Next: the shape of noise</em></div>

<!--
**10:40 to 12:24** · 139 words · 40 s activity

Step two. So far the fare followed the rule exactly. Real life does not.

The same four kilometre trip may cost 142 rupees today, 163 tomorrow, and 148 the day after. Traffic, rain and demand all push the price around.

We write this as: the fare we see equals an underlying pattern, plus noise. The fare is now a random variable, a quantity whose value we cannot know exactly in advance.

[Move the sigma slider.] The green line is the true rule. The dots are the fares. As I increase the noise, the dots spread out. Can any straight line pass through all of them now? No.

Even if we knew the true rule perfectly, we would still make errors. So a good model should learn the pattern, and should not chase the noise. Remember this. It returns when we talk about overfitting.
-->

---

<Step :n="2" />

# Noise often follows a bell curve

<div class="terms"><span>Gaussian</span><span>variance</span></div>

<div class="cols">
<div>

The **Gaussian** (or **normal**) distribution: <br>middle values are common, far ones are rare.

$$
Y\sim\mathcal{N}(\mu,\;\sigma^2)
$$

<div class="legend">

- $\sim$: “is drawn from”
- $\mu$ (“mu”): **mean**, the centre
- $\sigma$ (“sigma”): **standard deviation**, the spread
- $\sigma^2$: **variance**

</div>

<div class="example">

**Example:** 4 km fares with $\mu=150$, $\sigma=10$.<br>Most fares (95%) fall between NPR 130 and 170.

</div>

<div class="try">

**Predict:** increase $\sigma$. What happens to the peak?

</div>

<v-click>

It gets lower: the total area is always 1.

</v-click>

</div>
<Experiment kind="gaussian" />
</div>

<div class="takeaway"><span>Two numbers, <b>mean and spread</b>, describe the whole curve.</span><em>Next: summarising randomness</em></div>

<!--
**12:24 to 13:59** · 131 words · 35 s activity

Back to our fares. But what does the noise itself look like? Very often, like a bell.

This is the Gaussian, or normal, distribution. Values near the middle are common. Values far away are rare. Two numbers describe it completely. The mean, written mu, is the centre. It is the typical fare. The standard deviation, written sigma, is how wide it is.

For our four kilometre ride, take a mean of 150 and a sigma of 10. About two thirds of fares fall between 140 and 160, and about 95 percent between 130 and 170.

If I make sigma larger, what happens to the peak? [Wait, move the slider, click.] It gets lower, because the total area must stay equal to one.

You will meet this curve again today, including in the lecture on generative AI.
-->

---

<Step :n="2" />

# Averages settle as data grow

<div class="terms"><span>expectation</span><span>sample mean</span></div>

<div class="cols">
<div>

**Expectation** $\mathbb{E}[X]$: the long-run average.

<div class="example">

Fair die: $\mathbb{E}[X]=\frac{1+2+3+4+5+6}{6}=3.5$

Coin (heads $=1$, tails $=0$): $\mathbb{E}[X]=0.5$

</div>

More data, less wobble.<br>100 times more flips: about 10 times less spread.

<div class="try">

**Predict:** which jumps around more, 10 flips or 1000?

</div>

</div>
<Experiment kind="coin" />
</div>

<div class="takeaway"><span>A training loss is a <b>sample average</b> standing in for the long-run one.</span><em>Next: using information</em></div>

<!--
**13:59 to 15:43** · 128 words · 45 s activity

If single values jump around, what can we rely on? Averages.

The expectation of a random quantity is its long-run average. For a fair die it is 3.5, a value you can never actually roll. For a coin, counting heads as one, it is one half.

Which jumps around more: the share of heads in ten flips, or in a thousand? [Press Flip 1 a few times. Then Flip 10, New run, Flip 10 again. Then Flip 1000.]

With ten flips you can easily see thirty or seventy percent. With a thousand you stay close to fifty. A hundred times more data makes the wobble about ten times smaller.

This is why machine learning needs data. When we measure how wrong a model is, we average over the examples we have. That average stands in for the average over all rides that could ever happen.
-->

---
class: roomy
---

<Step :n="2" />

# Conditioning: zoom into a subgroup

<div class="terms"><span>conditional probability</span></div>

You booked a ride and are waiting by the road. Your rider **has not moved for 3 minutes**. Will they cancel?

$P(A\mid B)$ reads “**probability of A, given B**”: look only at the cases where B happened.

**What we know beforehand:**

<div class="cards known" style="grid-template-columns:repeat(3,1fr)">
<div class="card">

$P(\text{cancel})=5\%$

5 in 100 rides get cancelled

</div>
<div class="card">

$P(\text{still}\mid\text{cancel})=80\%$

cancelling riders mostly sit still

</div>
<div class="card">

$P(\text{still}\mid\text{come})=20\%$

coming riders: still in traffic

</div>
</div>

<div class="try">

**Vote:** your rider is sitting still. Is the chance of a cancel, $P(\text{cancel}\mid\text{still})$, about 80%, 50% or 17%?

</div>

<div class="takeaway"><span><i>P(A | B)</i> and <i>P(B | A)</i> are <b>different questions</b>.</span><em>Next: flip the condition</em></div>

<!--
**15:43 to 17:36** · 148 words · 45 s activity

So far we described uncertainty: fares vary, and averages settle. But often a new clue arrives. How much should it change what we believe?

You have all done this. You book a ride, you stand by the road, and on the map your rider is not moving. Three minutes. Will they cancel?

Here is what we know beforehand. Five rides in a hundred get cancelled. When a rider is going to cancel, eighty percent of the time they sit still first. But a rider who is coming also sits still twenty percent of the time, because of traffic. These numbers are invented for teaching.

The bar in the formula reads as given. Probability of still given cancel means: look only at the cancelled rides, and ask how many sat still.

Your question is the other way round. Given still, will they cancel? About eighty percent, fifty, or seventeen? [Take a show of hands for each. Do not reveal yet.]
-->

---
class: roomy
---

<Step :n="2" />

# Bayes' rule: a clue changes a probability

<div class="terms"><span>prior</span><span>likelihood</span><span>posterior</span></div>

<div class="cols">
<div>

We know $P(\text{still}\mid\text{cancel})$. <br>We want the **reverse**, $P(\text{cancel}\mid\text{still})$.

Imagine **10,000** rides:

<p><b>Step 1.</b> Split them using the 5% cancel rate.</p>

<p><b>Step 2.</b> Who sits still: 80% of cancels, 20% of the rest.</p>

<div class="example">

<b>Step 3.</b> Of all riders sitting still, how many cancel?

$\dfrac{400}{400+1900}=\dfrac{400}{2300}\approx17\%$

</div>

</div>
<div class="tree">
<div class="node">10,000 rides</div>
<div class="row fork"><span>5%</span><span>95%</span></div>
<div class="row"><div class="node">500 cancel</div><div class="node">9,500 come</div></div>
<div class="row fork"><span>80% sit still</span><span>20% sit still</span></div>
<div class="row"><div class="node hit"><b>400</b>still, then cancel</div><div class="node miss"><b>1,900</b>still, but come</div></div>
</div>
</div>

<div class="takeaway"><span>The <b>prior (base rate)</b> matters as much as the evidence.</span><em>Next: the formula</em></div>

<!--
**17:36 to 18:51** · 87 words · 35 s activity

We know how often a cancelling rider sits still. We want the reverse: given a still rider, how often is it a cancel? Let us imagine ten thousand rides.

Five percent are cancelled: five hundred. The other 9,500 riders come.

Now who sits still? Eighty percent of five hundred is four hundred. Twenty percent of 9,500 is 1,900. So 2,300 riders sit still, and only four hundred cancel. About seventeen percent. Why so low? Because riders who come are far more common. So do not cancel yet.
-->

---
class: roomy
---

<Step :n="2" />

# Bayes' theorem: the same steps in one line

<div class="cols">
<div>

**Bayes' theorem** is those three steps in one line:

$$
\begin{aligned}
P(\text{cancel}\mid\text{still})&=\frac{P(\text{still}\mid\text{cancel})\,P(\text{cancel})}{P(\text{still})}\\[6pt]
&=\frac{0.80\times0.05}{0.80\times0.05+0.20\times0.95}\approx17\%
\end{aligned}
$$

<div class="legend">

- **prior** $=5\%$: before you look
- **likelihood** $=80\%$: still, if cancelling
- **posterior** $=17\%$: after you see it

</div>

<div class="try">

**Rainy evening, 20% cancel?**<br>Change only the prior: 17% becomes **50%**.

</div>

</div>
<Experiment kind="bayes" />
</div>

<div class="takeaway"><span>Change the <b>prior</b>, and the same clue means something else.</span><em>Next: two kinds of task</em></div>

<!--
**18:51 to 19:58** · 90 words · 25 s activity

Bayes' theorem is these steps in one line. The top is our four hundred, the bottom is everyone sitting still. Three words to remember. The prior is what we believed before looking: five percent. The likelihood is how probable sitting still is for a rider who will cancel: eighty percent. The posterior is what we believe after seeing it: seventeen percent.

Now a rainy evening, when twenty percent of rides get cancelled. [Move the cancel rate slider to 20.] The same still rider now means fifty percent. The clue did not change. What we believed beforehand did.
-->

---

<Step :n="2" />

# Two kinds of task: regression and classification

A model guesses. **What kind of answer** do we want? That decides the loss.

<div class="tasks">

| | **Regression** | **Classification** |
|---|:---:|:---:|
| Question | What will the **fare** be? | Will the rider **accept**? Bike, taxi or bus? |
| Model's output | a number: NPR 225 | a probability: 0.9 accept |
| Real answer | NPR 230 | accepted, or declined |
| What is uncertain | bell-shaped noise around the fare | yes or no |
| Loss | **squared** (MSE) or **absolute** (MAE) error | **cross-entropy** |

</div>

<div class="flex gap-4 justify-center my-2">
<img src="/head-regression.svg?v=12" class="mx-auto" style="width:37%; margin:0" alt="Regression head: features, weighted sum, score z, straight line, fare estimate, squared error loss" />
<img src="/head-binary-preview.svg?v=12" class="mx-auto" style="width:37%; margin:0" alt="Two-class head: features, weighted sum, score z, squashed to a number between 0 and 1, the probability of accept" />
</div>

<p class="muted">Bayes' rule is not a third task: it tells how a clue changes a probability.</p>

<div class="takeaway"><span>A <b>number</b> is regression. A <b>category</b> is classification.</span><em>Next: regression loss</em></div>

<!--
**19:58 to 20:41** · 71 words · 10 s activity

Before we build a loss, ask what kind of answer we want.

What will the fare be? The answer is a number. That is regression. Will the rider accept? The answer is a category, yes or no, and the model gives a probability. That is classification.

[Ask: is predicting rain tomorrow regression or classification? And the amount of rain?]

The two have different losses. We start with regression.

Below are the same two tasks as pictures. Only the last box and the loss differ.
-->

---
clicks: 1
---

<Step :n="2" />

# Regression loss: squared or absolute error

The real fare is **140**. Model A guesses **130**, B **120**, C **150**. How wrong is each?

<div class="cols even" style="align-items:start">
<div>

<div class="reveal" :class="{ ask: $clicks < 1 }">

| Model | Guess $\hat y$ | Error $y-\hat y$ | Absolute $\lvert y-\hat y\rvert$ | Squared $(y-\hat y)^2$ |
|---|---:|---:|---:|---:|
| **A** | 130 | 10 | **10** | **100** |
| **B** | 120 | 20 | **20** | **400** |
| **C** | 150 | −10 | **10** | **100** |

</div>

<div class="swap">
<div :style="{ visibility: $clicks < 1 ? 'visible' : 'hidden' }">

<div class="try">

**Predict:** B's error is two times A's.<br>Should B's loss be two times A's, or more?

</div>

</div>
<div :style="{ visibility: $clicks >= 1 ? 'visible' : 'hidden' }">

B vs A, **two times** the error:<br>absolute **doubles**, squared is **four times**.

C is too high: drop the sign, or ±10 cancel.

$$
\text{MSE}=\frac1n\sum_{i=1}^{n}(y_i-\hat y_i)^2\qquad\text{MAE}=\frac1n\sum_{i=1}^{n}\lvert y_i-\hat y_i\rvert
$$

A, B, C as three rides: $\text{MSE}=200$, $\text{MAE}\approx13.3$.

</div>
</div>

</div>
<div :style="{ visibility: $clicks >= 1 ? 'visible' : 'hidden' }">
<img src="/sqerr.svg?v=4" class="w-full" alt="Two loss curves with errors of minus 10, 10 and 20: squared error is a parabola, absolute error a V shape" />

- **MSE** (usual): big misses hurt most.
- **MAE**: use when some fares are wrong entries.

</div>
</div>

<div class="takeaway"><span :style="{ visibility: $clicks >= 1 ? 'visible' : 'hidden' }"><b>MSE</b> squares each error; <b>MAE</b> only drops the sign.</span><em>Next: minimise it</em></div>

<!--
**20:41 to 22:12** · 153 words · 20 s activity

We start with the fare. The real fare was 140 rupees. Model A guessed 130, so it is wrong by 10. Model B guessed 120, so it is wrong by 20. Model C guessed 150, too high, so its error is minus 10. Should B be punished twice as much as A, or more? [Let them answer.]

[Click.] We square the error. A costs 100 and B costs 400. Twice the error, four times the loss. C costs the same as A: squaring removes the sign. Without that, plus ten and minus ten would cancel to zero. Average this over all rides and you have the mean squared error.

Why not just drop the sign? That is MAE, the V shape. It is a fair loss, and one wild fare pulls it much less. But its slope stays the same size right up to the bottom, so training settles less smoothly. MSE is the usual first choice.
-->

---
class: roomy
---

<Step :n="3" />

# Training: model, loss, optimiser

<div class="terms"><span>training</span><span>optimiser</span></div>

<div class="cards">
<div class="card">

### 1. Model
$\hat y=f_\theta(\mathbf{x})$

<p>A function with adjustable parameters.</p>

<p class="muted">Ours: fare = w × distance + b</p>

</div>
<div class="card">

### 2. Loss
$L(\theta)$

<p>One number: how wrong are we on average?</p>

<p class="muted">Ours: mean squared error</p>

</div>
<div class="card">

### 3. Optimiser
$\theta\leftarrow\theta-\eta\nabla L$

<p>An algorithm that updates the parameters.</p>

<p class="muted">Ours: gradient descent</p>

</div>
</div>

<div class="legend">

- $\theta$ (“theta”): all the parameters, here $w$ and $b$
- $\leftarrow$: replace by
- $\eta$ (“eta”): step size
- $\nabla L$: gradient, the uphill direction

</div>

<div class="takeaway"><span>Training = <b>updating parameters</b> to minimise the loss.</span><em>Next: try it yourself</em></div>

<!--
**22:12 to 23:05** · 83 words · 15 s activity

Step three: learning. We can now say what learning means, with three parts.

A model: a function with adjustable numbers, called parameters. For us, fare equals a weight times distance plus a bias.

A loss: one number that says how wrong the model is on average.

And an optimiser: a method that changes the parameters to make the loss smaller.

Spam filters, fare prediction and language models all fit these three boxes. Training simply means turning the knobs until the loss is low.
-->

---

<Step :n="3" />

# Fit the fare line by hand

<div class="terms"><span>linear regression</span><span>parameters</span></div>

<div class="cols">
<div>

$$
\hat y=wx+b
$$

<div class="legend">

- $x$: distance in km
- $\hat y$: predicted fare in NPR
- $w$: weight (slope), rupees per km
- $b$: bias (intercept)

</div>

$$
\text{MSE}=\text{average of }(y-\hat y)^2
$$

<div class="try">

**Challenge:** get the mean squared error (MSE) below 10.

</div>

</div>
<Experiment kind="regression" />
</div>

<div class="takeaway"><span><v-click>Best fit: <b>w ≈ 24.7, b ≈ 51.3</b>, so a 7 km ride ≈ NPR 224.</v-click></span><a class="play" href="https://playground.tensorflow.org/#problem=regression&dataset=circle&regDataset=reg-plane&activation=linear&networkShape=&learningRate=0.03&regularization=none&regularizationRate=0&noise=0&percTrainData=70&batchSize=10&showTestData=false&discretize=false&x=true&y=true" target="_blank" title="regression with no hidden layer">▶ Try: regression</a><em>Next: stop guessing</em></div>

<!--
**23:05 to 25:17** · 157 words · 60 s activity

Before the computer does it, you do it.

Here are six rides, slightly noisy. The line is your model. The dashed lines are its mistakes. We square each mistake, so positive and negative errors cannot cancel, and big ones count more. The average is the mean squared error.

Your challenge is to get it below 10. Take one minute on your own device. Or shout instructions and I will move the sliders.

[Let them try. Then click to show the best fit.]

The best line is close to 25 rupees per kilometre, plus 50. That means seven kilometres costs about 224 rupees. You guessed 225 at the start of the hour. Now you have a way to measure how good a guess is.

Remember theta at the start, 25 and 50? The computer's best answer is very close to it. But you searched by trial and error. That works with two knobs. A large model has billions. We need to know which way to turn each one.
-->

---
class: roomy
---

<Step :n="3" />

# The gradient says which way

<div class="terms"><span>gradient</span><span>partial derivative</span></div>

**Loss** for one ride: the squared error of our line.

$$
\ell=(\hat y-y)^2,\qquad \hat y=wx+b
$$

**Gradient** = how much this loss changes when a parameter changes slightly:

$$
\frac{\partial\ell}{\partial w}=2(\hat y-y)\,x\qquad\frac{\partial\ell}{\partial b}=2(\hat y-y)
$$

<div class="legend">

- $\frac{\partial\ell}{\partial w}$: change in loss per small change in $w$
- $\hat y-y$: how far off we are
- $x$: the input

</div>

<div class="example">

**Example:** ride $x=4$ km, true $y=150$ (NPR), start $w=10,\ b=0$.<br>So $\hat y=40$ and $\ell=(40-150)^2=12{,}100$.

$\frac{\partial\ell}{\partial w}=2\times(40-150)\times4=-880$. Negative: **raising** $w$ lowers loss.

</div>

<div class="takeaway"><span>The gradient points <b>uphill</b>, so we step the other way.</span><em>Next: take the steps</em></div>

<!--
**25:17 to 26:33** · 142 words · 10 s activity

The answer is the gradient. It tells us how much the loss changes when we change a parameter a little.

First, the loss for one ride: the guess minus the real fare, squared. The gradient for the weight is then two, times the error, times the input. Do not worry about the derivation.

Take a ride of four kilometres that cost 150 rupees. Start with a weight of ten and no bias. The model predicts 40 rupees, much too low. Two, times forty minus one hundred and fifty, times four, gives minus 880. A negative gradient means that increasing the weight will reduce the loss.

So the gradient points uphill, towards more loss. We walk the opposite way. If you know the chain rule from calculus, that is all this is. Near the end we will run it through a small network.
-->

---

<Step :n="3" />

# Gradient descent

<div class="terms"><span>gradient descent</span><span>learning rate</span></div>

<div class="cols">
<div>

$$
\text{new }w=\text{old }w-\eta\times\text{gradient}
$$

<div class="legend">

- $w$: the parameter (weight)
- $\eta$: step size, or learning rate
- gradient: steepness at the current point

</div>

<div class="example">

Toy loss $L(w)=(w-2.5)^2$, gradient $2(w-2.5)$.

At $w=-2$: gradient $=-9$.<br>With $\eta=0.2$: new $w=-2+1.8=-0.2$.

</div>

<div class="try">

**Predict, then try:** $\eta=0.05,\ 0.5,\ 0.9,\ 1.1$

</div>

<v-click>

Slow, one jump, bouncing, flying away (on this curve).

</v-click>

</div>
<Experiment kind="gradient" />
</div>

<div class="takeaway"><span>Too small is slow. <b>Too large never arrives.</b></span><em>Next: when data are huge</em></div>

<!--
**26:33 to 28:49** · 122 words · 80 s activity

Now repeat that step many times. New weight equals old weight, minus a step size, times the gradient. This is gradient descent.

Here is a simple bowl-shaped loss with its lowest point at 2.5. We start at minus two. Which way will the point move? [Wait, then press 1 step.] Right, towards the bottom.

The step size, also called the learning rate, is something we choose. Predict what happens with a very small one, a medium one, and a large one.

[Try 0.05, then 0.5, then 0.9, then 1.1. Reset each time. Then click.]

Too small, and we crawl. Just right, and we arrive quickly. A bit large, and we bounce from side to side. Too large, and we fly away: the loss grows with every step. When your own training produces very large numbers, check the learning rate first.
-->

---
class: roomy
---

<Step :n="3" />

# Stochastic gradient descent

<div class="terms"><span>SGD</span><span>mini-batch</span><span>epoch</span></div>

Checking **every** example before each step is slow. Use a small random **mini-batch** instead.

<div class="cards">
<div class="card">

### 1. Sample
Pick a few examples at random

</div>
<div class="card">

### 2. Step
Compute their average gradient, then update the parameters

</div>
<div class="card">

### 3. Repeat
Seeing all data once is one **epoch**

</div>
</div>

<div class="example">

**Example:** 1,000,000 examples, batches of 100. That is **10,000 updates** per epoch instead of 1.

</div>

$$
\nabla L\approx\frac1{|B|}\sum_{i\in B}\nabla\ell_i
$$

<div class="legend">

- $B$: the mini-batch
- $|B|$: how many examples are in it
- $\approx$: a noisy estimate, like a few coin flips

</div>

<div class="takeaway"><span>This loop, with refinements, <b>trains today’s large models</b>.</span><em>Next: better steps</em></div>

<!--
**28:49 to 29:48** · 107 words · 10 s activity

There is one practical problem. To compute the gradient exactly, we must look at every example before taking a single step. With a million rides, that is slow.

So we take a small random group, called a mini-batch, compute the gradient on it, and step immediately. Then we take another group.

The estimate is noisy, like our few coin flips, but it is usually good enough. With a million examples and batches of one hundred, we take ten thousand steps in one pass through the data, instead of one. One full pass is called an epoch.

This loop, with improvements, is how today's large models are trained.
-->

---

<Step :n="3" />

# Better optimisers: momentum and Adam

<div class="terms"><span>momentum</span><span>Adam</span></div>

<div class="cols">
<div>

In a narrow valley, plain gradient descent<br>**zig-zags** on the steep side, **crawls** along the flat.

- **Momentum**: keep part of the last step, like a ball
- **RMSProp**: each parameter gets its own step size
- **Adam**: both ideas together

$$
v\leftarrow\beta v+\nabla L,\qquad\theta\leftarrow\theta-\eta v
$$

<div class="legend">

- $v$: velocity, the remembered direction
- $\beta$ (“beta”): how much to remember, e.g. 0.9

</div>

<div class="try">

**Try:** press “10 steps” a few times.<br>Who gets to the bottom first?

</div>

</div>
<Experiment kind="optim" />
</div>

<div class="takeaway"><span>Same gradients, <b>smarter steps</b>. Adam is a common default.</span><em>Next: accept or decline</em></div>

<!--
**29:48 to 31:34** · 133 words · 45 s activity

What are those improvements? Picture a long narrow valley. It is steep from side to side and almost flat along its length. Plain gradient descent jumps between the steep walls, and crawls along the floor.

Momentum remembers part of the previous step, like a ball rolling downhill. The side to side jumps partly cancel, and the forward movement builds up.

A second idea gives every parameter its own step size. Adam combines both ideas.

[Press 10 steps five times.] Orange is gradient descent, blue is momentum, green is Adam. After fifty steps, the orange one is still far from the bottom. The other two are very close.

This is a toy example, and on other problems the ranking can change. But when you see Adam in code, you now know what it is doing: same gradients, smarter steps.
-->

---

<Step :n="3" />

# Classification: logistic regression

<div class="terms"><span>classification</span><span>logistic regression</span></div>

<div class="cols">
<div>

Will a rider accept your request?<br>We want an answer between 0 and 1.

$$
\hat p=\sigma(z)=\frac1{1+e^{-z}},\qquad z=wx+b
$$



<div class="legend">

- $z$: logit (linear score), any number
- $\sigma$ (“sigmoid”): maps it to between 0 and 1
- $\hat p$: predicted chance of acceptance
- $e\approx2.718$

</div>

<div class="example">

$z=-2\to12\%$, $z=0\to50\%$, $z=2\to88\%$

</div>

<div class="try">

**Try:** lower the loss. Then make $w$ very steep.<br>What happens to the wrong dots?

</div>


</div>
<Experiment kind="sigmoid" />
</div>

<div class="takeaway"><span>This is <b>logistic regression</b>: linear score, sigmoid, cross-entropy.</span><em>Next: its loss</em></div>

<!--
**31:34 to 33:18** · 150 words · 35 s activity

We can now fit a number. Back to classification: will a rider accept your request? We want a probability, between zero and one.

We take the same weighted sum as before, and pass it through an S-shaped function called the sigmoid. A score of zero becomes fifty percent. A large positive score gets close to one, and a large negative score close to zero.

[Move the sliders.] The dots are riders who accepted or declined. Let us lower the loss shown here, called cross-entropy. We will see where it comes from on the next slide. Now watch what happens if I make the curve very steep. The model becomes very sure of itself, and each dot on the wrong side now costs a lot.

This is logistic regression. It is simple, widely used, and a very good first model to try. But its boundary between yes and no is still a straight line.
-->

---

<Step :n="3" />

# Classification loss: likelihood and −log

<div class="terms"><span>maximum likelihood</span><span>cross-entropy</span></div>

A ride app guesses: **will a rider accept your offer?** You offer **NPR 100**: declined. Then **NPR 200**: accepted. 

Each model **predicted** the chance of *accept*. 

Score it on **what really happened**: declined means $1-P(\text{accept})$. That number is its **likelihood**.

<div class="events">

| Model | **Observation 1**<br>❌ NPR 100 declined | **Observation 2**<br>✅ NPR 200 accepted | **…**<br>more rides | Likelihood (multiply) | Loss $=-\log$ (add) |
|---|:---:|:---:|:---:|:---:|:---:|
| **A** | $P(\text{accept})=0.2$<br>likelihood $=\mathbf{0.8}$ | $P(\text{accept})=0.9$<br>likelihood $=\mathbf{0.9}$ | … | $0.8\times0.9\times\dots$<br>first two: **0.72** | $-(\log0.8+\log0.9+\dots)$<br>first two: **0.33** |
| **B** | $P(\text{accept})=0.5$<br>likelihood $=\mathbf{0.5}$ | $P(\text{accept})=0.6$<br>likelihood $=\mathbf{0.6}$ | … | $0.5\times0.6\times\dots$<br>first two: **0.30** | $-(\log0.5+\log0.6+\dots)$<br>first two: **1.20** |

</div>

<div class="below">
<div>

$$
\text{loss}=\sum_{i=1}^{n}-\log p_i
$$

<div class="legend">

- $p_i$: chance given to what really happened
- $\sum$: add over all $n$ rides

</div>

</div>
<div>

<p><b>Why −log?</b> Same winner as −likelihood,<br>but a <b>sum</b> we can compute and learn from.</p>
<img src="/neglog.svg?v=20" alt="Curve of loss equal to minus log p: 0.9 gives 0.11, 0.5 gives 0.69, 0.1 gives 2.3, 0.05 gives 3.0" />

</div>
</div>

<div class="takeaway"><span>Higher likelihood, <b>lower loss</b>. This −log loss is <b>cross-entropy</b>.</span><em>Next: a confident mistake</em></div>

<!--
**33:18 to 34:50** · 146 words · 25 s activity

How do we score a probability? We ask how probable each model made what really happened.

You offer one hundred rupees and it is declined, then two hundred and it is accepted. [Ask: what does each model believe about price?] Which model explains this better?

The first was declined. Model A gave accept 0.2, so decline 0.8. The second was accepted, at 0.9. Multiply: 0.72. Model B gets 0.5 times 0.6, or 0.30.

This is the likelihood, and picking the model that makes it largest is maximum likelihood.

Multiplying a million small numbers is a problem for a computer. The logarithm turns multiplication into addition, and a minus sign makes smaller better. That is the loss: A gets 0.33, B gets 1.20.

Look at the curve. Near one, almost no loss. Near zero, it shoots up: sure and wrong pays heavily. Making the data likely and making the loss small are the same goal.
-->

---
clicks: 1
---

<Step :n="3" />

# Classification loss: confident mistakes

<div class="terms"><span>negative log-likelihood</span></div>

A third ride: you offer **NPR 250** in heavy rain, and it is **declined**. Model A was sure it would be accepted.

<div class="events three" :class="{ ask: $clicks === 0 }">

| Model | **Observation 1**<br>❌ NPR 100 declined | **Observation 2**<br>✅ NPR 200 accepted | **Observation 3**<br>❌ NPR 250, rain | Likelihood (multiply) | Loss $=-\log$ (add) |
|---|:---:|:---:|:---:|:---:|:---:|
| **A** | $P(\text{accept})=0.2$<br>likelihood $=\mathbf{0.8}$ | $P(\text{accept})=0.9$<br>likelihood $=\mathbf{0.9}$ | $P(\text{accept})=0.95$<br>likelihood $=\mathbf{0.05}$ | $0.8\times0.9\times0.05$<br>$=$ **0.036** | $-(\log.8+\log.9+\log.05)$<br>$=0.22+0.11+{\color{#dc2626}\mathbf{3.00}}$<br>$=$ **3.33** |
| **B** | $P(\text{accept})=0.5$<br>likelihood $=\mathbf{0.5}$ | $P(\text{accept})=0.6$<br>likelihood $=\mathbf{0.6}$ | $P(\text{accept})=0.65$<br>likelihood $=\mathbf{0.35}$ | $0.5\times0.6\times0.35$<br>$=$ **0.105** ✔ | $-(\log.5+\log.6+\log.35)$<br>$=0.69+0.51+1.05$<br>$=$ **2.25** ✔ |

</div>

<div class="below big-curve">
<div>

<div class="try" v-if="$clicks === 0">

**Predict:** A was ahead after two rides. Who wins now?

</div>

<div class="example" v-else>

A was **95% sure and wrong**: 
<br>that one ride costs **3.00**, and **B now wins**. 

One surprise does not prove A is bad: 
<br> <b>over many rides it averages out</b>.

</div>

</div>
<img src="/neglog.svg?v=20" alt="Curve of loss equal to minus log p, with 0.05 giving a loss of 3.0" />
</div>

<div class="takeaway"><span><b>Confident and wrong</b> costs far more than unsure.</span><em>Next: more than two choices</em></div>

<!--
**34:50 to 35:46** · 78 words · 20 s activity

Now a third ride. You offer 250 in heavy rain, and it is declined. Model A was 95 percent sure it would be accepted. Model B was less sure. Who has the lower loss now? [Let them guess. Click.]

A gave only 0.05 to what really happened. On the curve that is far up the steep part, so this single ride costs 3.00, and B now wins. One surprising ride does not prove A is bad. Over many rides it averages out.
-->

---

<Step :n="3" />

# Classification: more than two choices

<div class="terms"><span>multi-class</span><span>softmax</span></div>

**Bike, taxi or bus?** The model gives **one score per choice**, each with its own weights: $z_k=\mathbf{w}_k\cdot\mathbf{x}+b_k$

<div class="cols even">
<div>

**Softmax** turns scores into probabilities:

$$
p_k=\frac{e^{z_k}}{\sum_j e^{z_j}}
$$

Make every score positive with $e^{z}$,<br>then divide by the total.

</div>
<div>

| Choice | Score $z$ | $e^{z}$ | Probability |
|---|---:|---:|---:|
| 🏍️ Bike | 2.0 | 7.39 | **0.67** |
| 🚕 Taxi | 1.0 | 2.72 | **0.24** |
| 🚌 Bus | 0.0 | 1.00 | **0.09** |
| Total | | 11.11 | 1.00 |

</div>
</div>

<div class="example">

You took the **taxi**. Loss $=-\log 0.24=1.41$. It is the same **cross-entropy**: only the probability of what happened counts.

</div>

**Output head:** the last layer. Change the head to change the task.

<img src="/heads.svg?v=20" class="mx-auto" style="height:135px" alt="Features distance, time and passengers go through a weighted sum into three output heads: regression with one output and no activation, two classes with one output and a sigmoid, three classes with three outputs and a softmax" />

<div class="takeaway"><span><b>Softmax</b>: one score per class, probabilities that add to 1.</span><em>Next: is low loss enough?</em></div>

<!--
**35:46 to 36:49** · 105 words · 15 s activity

Many questions have more than two answers: bike, taxi or bus?

The model computes one score per choice. Softmax raises e to each score, so all are positive, then divides by the total, so they add to one.

Scores two, one and zero become 67, 24 and 9 percent.

You took the taxi: the loss is minus log 0.24, the same cross-entropy. With two classes, softmax is exactly the sigmoid.

In the figure, only the output head changes: a number for a fare, a sigmoid for yes or no, softmax for several classes. A language model does this over many thousands of possible next tokens.
-->

---

<Step :n="4" />

# The real test is unseen data

<div class="terms"><span>underfitting</span><span>overfitting</span></div>

<div class="cols">
<div>

Like an exam: memorising old answers<br>is not understanding.

<div class="legend">

- **training data**: examples used to fit
- **test data**: examples not used for fitting
- **underfitting**: too simple, bad on training and new
- **overfitting**: great on training, worse on new

</div>

<div class="try">

**Predict:** flat, straight or wiggly?<br>Which is best on training data? On test data?

</div>

<v-click>

Flat **underfits**. Straight is just right.<br>Wiggly **overfits**: zero training error, high test error.

</v-click>

</div>
<Experiment kind="generalization" />
</div>

<div class="takeaway"><span>Too simple <b>underfits</b>. Too flexible <b>overfits</b>.</span><a class="play" href="https://playground.tensorflow.org/#problem=classification&dataset=gauss&regDataset=reg-plane&activation=relu&networkShape=8,8,8&learningRate=0.03&regularization=none&regularizationRate=0&noise=50&percTrainData=10&batchSize=10&showTestData=true&discretize=false&x=true&y=true&seed=0.40808" target="_blank" title="force overfitting">▶ Try: overfitting</a><em>Next: how to tell</em></div>

<!--
**36:49 to 38:12** · 94 words · 40 s activity

Step four. Is a small loss enough?

A student who memorises last year's answers can ace last year's paper and fail this year's.

Circles are training data, diamonds are held back for testing. Flat, straight or wiggly: which is best on the training points, and which on the test points?

[Press all three buttons. Then click.]

The flat line ignores the input and is bad on both: underfitting. The wiggly curve has zero training error but does worse than the straight line on new points: it learned the noise. That is overfitting. What we care about is the next ride.
-->

---

<Step :n="4" />

# Validation and regularisation

<div class="terms"><span>validation set</span><span>hyperparameter</span><span>regularisation</span></div>

<div class="cards slim">
<div class="card">

### Train
Like homework: fit the parameters

</div>
<div class="card">

### Validation
Like a mock exam: choose the model and hyperparameters

</div>
<div class="card">

### Test
Like the final exam: use once

</div>
</div>

**When it overfits:** get more data, simplify the model, **regularise**, or stop early.<br>Neural networks also use **dropout**: switch off random units while training.

<div class="cols even">
<div>

**Regularise** = minimise $L(\theta)+\lambda\cdot$ **penalty**

| Name | Penalty | Effect on weights |
|---|---|---|
| **L2** (ridge) | $\theta_1^2+\theta_2^2+\dots$ | all get smaller |
| **L1** (lasso) | $\lvert\theta_1\rvert+\lvert\theta_2\rvert+\dots$ | some become **exactly 0** |

<div class="legend">

- $L(\theta)$: training error
- $\lambda$: penalty strength

</div>

<div class="try">

**Try** (L2 here): move λ.<br>Too small overfits, too large underfits.

</div>

</div>
<Experiment kind="regularise" />
</div>

<div class="takeaway"><span>A test score is only meaningful if the test set was <b>never used to decide</b>.</span><a class="play" href="https://playground.tensorflow.org/#problem=classification&dataset=gauss&regDataset=reg-plane&activation=relu&networkShape=8,8,8&learningRate=0.03&regularization=L2&regularizationRate=0.03&noise=50&percTrainData=10&batchSize=10&showTestData=true&discretize=false&x=true&y=true&seed=0.40808" target="_blank" title="same data as the overfitting demo, now with L2">▶ Try: add L2</a><em>Next: beyond lines</em></div>

<!--
**38:12 to 39:21** · 107 words · 20 s activity

So we split the data. Training is homework, validation is the mock exam for choosing models, and test is the final exam, used once.

If a model overfits, get more data, simplify it, stop earlier, or penalise large weights. That last one is regularisation. In neural networks there is also dropout: each training step switches off some units at random, so no unit can be relied on too much.

The wiggly curve needs very large weights. Raise lambda: they shrink, the curve calms, and test error falls from 2.38 to 0.17. Too far, and it goes flat and underfits.

L2 adds squared weights and shrinks them all. L1 adds absolute values and pushes some to exactly zero, dropping features. Settings you choose yourself, like this strength or the learning rate, are hyperparameters.
-->

---

<Step :n="5" />

# Limit of linear models: XOR

<div class="terms"><span>decision boundary</span><span>linear separability</span></div>

<div class="cols">
<div>

Rule: **blue** if the two inputs have the same sign.

| $x_1$ | $x_2$ | colour |
|---:|---:|---|
| 1 | 1 | blue |
| −1 | −1 | blue |
| 1 | −1 | orange |
| −1 | 1 | orange |

A linear model cuts the plane with<br>**one straight line**.

<div class="try">

**Challenge:** get all 4 correct.

</div>

<v-click>

Impossible: 3 of 4 is the best.<br>**Two** lines could do it: the network draws them next.

</v-click>

</div>
<Experiment kind="xor" />
</div>

<div class="takeaway"><span>More training cannot fix a model that <b>cannot express</b> the answer.</span><em>Next: create better features</em></div>

<!--
**39:21 to 40:47** · 110 words · 35 s activity

Step five. When is a straight line not enough? Let us leave the rides for a moment and look at the smallest puzzle that breaks it.

Four points. The colour is blue when the two inputs have the same sign, and orange when they differ. Try to separate blue from orange with one line. [Move the sliders. Let them suggest.]

Three out of four is the best you can do. [Click.] This is called the XOR problem. In the usual words, the classes are not linearly separable: no straight decision boundary works.

More data and more training will not help. The model simply cannot express the answer. We need a different kind of model, or better features.
-->

---

<Step :n="5" />

# Hidden layers: solving XOR

<div class="terms"><span>hidden layer</span><span>ReLU</span><span>MLP</span></div>

<div class="cols">
<div>

<XorNet />

<div class="try">

**Try:** click a row, then switch views.<br>Why is one line now enough?

</div>

</div>
<Experiment kind="mlp" />
</div>

<div class="takeaway"><span>A hidden layer makes the problem <b>easy</b>. I chose the weights; training <b>learns</b> them.</span><a class="play" href="https://playground.tensorflow.org/#problem=classification&dataset=xor&regDataset=reg-plane&activation=relu&networkShape=4&learningRate=0.03&regularization=none&regularizationRate=0&noise=0&percTrainData=70&batchSize=10&showTestData=false&discretize=false&x=true&y=true" target="_blank" title="XOR with 4 hidden units">▶ Try: XOR solved</a><em>Next: the bend</em></div>

<!--
**40:47 to 41:40** · 72 words · 20 s activity

The trick: first compute two new features, then draw the line.

Each feature is a dot product followed by ReLU: keep a positive value, otherwise zero. This bend is called an activation function.

[Click the four rows: watch each value move through the network. Then switch the view.] The two orange points land on the same spot, and one line separates the colours.

This is a small neural network. Without the bend, all layers collapse into one linear step. I chose these numbers; training can find them.
-->

---

<Step :n="5" />

# Activation functions: the bend

<div class="terms"><span>activation function</span></div>

The bend is called the **activation function**. Without it, many layers collapse into one line.

<img src="/activations.svg?v=3" class="mx-auto my-2" style="width:96%" alt="Output activations linear, sigmoid and softmax, and hidden activations tanh, ReLU and Leaky ReLU: curve, strength and weakness of each" />

For hidden layers, start with **ReLU**.

<div class="takeaway"><span>Hidden layers must bend. The <b>output follows the task</b>.</span><a class="play" href="https://playground.tensorflow.org/#problem=classification&dataset=circle&regDataset=reg-plane&activation=linear&networkShape=4,2&learningRate=0.03&regularization=none&regularizationRate=0&noise=0&percTrainData=70&batchSize=10&showTestData=false&discretize=false&x=true&y=true" target="_blank" title="circle with a linear activation">▶ Try: no bend</a><em>Next: back to our fare</em></div>

<!--
**41:40 to 42:12** · 58 words · 5 s activity

The last layer follows the task: linear, meaning no bend, for a fare, sigmoid for yes or no, softmax for many classes. Hidden layers must bend. Sigmoid and tanh flatten at both ends, so learning slows. ReLU does not flatten for positive values, so it is the usual first choice. Leaky ReLU keeps a small slope below zero.
-->

---

<Step :n="5" />

# Our fare with a hidden layer

<div class="terms"><span>MLP</span></div>

The same step for our **fare**: put a hidden layer before the output.

<img src="/head-regression-mlp.svg?v=13" class="mx-auto my-3" style="height:250px" alt="Regression with a hidden layer: features, four ReLU hidden units, score, fare estimate" />

The **output head and loss stay the same**. **Training learns** the features in the middle.

<div class="takeaway"><span>Same head, same loss. The <b>features are now learned</b>.</span><em>Next: go deeper</em></div>

<!--
**42:12 to 42:28** · 23 words · 5 s activity

For our fare, a hidden layer builds new features, such as rush hour in the rain. Output head and loss stay the same.
-->

---
class: roomy
---

<Step :n="5" />

# Deep networks: stack more layers

<div class="terms"><span>deep learning</span></div>

<img src="/deep-net.svg?v=1" class="w-full" alt="A deep network: pixels, then edges, shapes and parts in three hidden layers, then an output head" />

This is **deep learning**: nobody designs the features, **training learns every layer**.<br>The output head is the same as before.

<div class="takeaway"><span>Each layer builds on the one before.</span><a class="play" href="https://playground.tensorflow.org/#problem=classification&dataset=spiral&regDataset=reg-plane&activation=relu&networkShape=8,8,8,8&learningRate=0.03&regularization=none&regularizationRate=0&noise=0&percTrainData=70&batchSize=10&showTestData=false&discretize=false&x=true&y=true" target="_blank" title="a deep network on a spiral">▶ Try: spiral</a><em>Next: how it learns</em></div>

<!--
**42:28 to 42:45** · 25 words · 5 s activity

Stack more layers for a deep network. In photos, early layers find edges, later ones parts, the last names the object. Training finds all this.
-->

---

<Step :n="5" />

# How a neural network is trained

<div class="terms"><span>forward pass</span><span>backpropagation</span><span>chain rule</span></div>

Start with random weights, then repeat: **1.** forward pass, **2.** loss, **3.** backward pass, **4.** update.

<div class="cols" style="grid-template-columns:1.45fr 1fr">
<img src="/tiny-net.svg?v=5" class="w-full" alt="Forward formulas above the network, loss formula at the loss node, gradient formulas below, flowing backward" />
<div class="chain">

**Every gradient** (blue forward, orange back):

| unit | $w$ from $x_1,x_2$ | $h$ | gradient for $v$ | gradient for $w$ |
|---|---|---:|---:|---|
| $h_1$ | 1, 1 | 3 | −24 | −16, −8 |
| $h_2$ | 1, −1 | 1 | −8 | −48, −24 |
| $h_3$ | −1, 1 | 0 | 0 | 0, 0 |
| $h_4$ | −1, −1 | 0 | 0 | 0, 0 |

</div>
</div>

**Update** every weight, $w \leftarrow w-0.005\times$ gradient: new $\hat y\approx 8.45$, loss **16 → 2.4**.

<div class="takeaway"><span>Forward, loss, backward, update. <b>Repeat.</b></span><a class="play" href="https://playground.tensorflow.org/#activation=relu&dataset=xor&batchSize=10&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4&percTrainData=70&showTestData=false&discretize=false" target="_blank">▶ Try: watch it train</a><em>Next: put it together</em></div>

<!--
**42:45 to 44:44** · 96 words · 75 s activity

Training is four steps: forward, loss, backward, update. This network has the same shape as the Playground: two inputs, four hidden units, one output. It guesses six, the truth is ten, so the loss is sixteen.

Backward, we start with minus eight at the output and multiply by small slopes. Two units are off, so their weights get no gradient this time. In PyTorch all this is one line, loss dot backward.

One small step drops the loss from sixteen to about 2.4.

[Open the Playground link. Press play. Then remove the hidden layer, reset, and play again.] With a hidden layer it solves XOR in seconds. Without it, it cannot.
-->

---
class: roomy
---

# The whole hour in one line

<div class="terms"><span>empirical risk minimisation</span></div>

$$
\theta^{*}=\arg\min_{\theta}\;\frac1n\sum_{i=1}^{n}\ell\big(f_\theta(\mathbf{x}_i),\,y_i\big)
$$

<p class="text-center">In words: find the parameters that <b>minimise the average loss</b>.</p>

<div class="words">

| Symbol | Meaning | Step | Words you can now use |
|---|---|---|---|
| $\mathbf{x}_i$ | Data as vectors | Represent | feature, vector, matrix, dimension |
| $\ell$ | Squared or absolute error, or −log probability | Uncertainty, Learn | expectation, variance, Gaussian, prior, likelihood, posterior, maximum likelihood, MSE, MAE, cross-entropy |
| $\arg\min_\theta$ | Gradient descent | Learn | gradient, learning rate, SGD, mini-batch, epoch, momentum, Adam, backpropagation |
| $\frac1n\sum$ | Stand-in for unseen data | Generalise | train, validation, test, underfitting, overfitting, generalisation, L1 and L2 regularisation |
| $f_\theta$ | Line, logistic model or MLP | Go nonlinear | weights, bias, linear and logistic regression, softmax, activation function, MLP, deep network |

</div>

<div class="takeaway"><span>Same words, from this small ride to <b>large models</b>.</span><em>Next: images</em></div>

<!--
**44:44 to 45:54** · 130 words · 10 s activity

Remember the equation from the beginning? You can now read it.

x is our ride as a vector. f is the model: a line, a logistic model or a network. The loss measures each mistake. We average it over the data, as a stand-in for rides we have not seen. And we search for the parameters that make it smallest, with gradient descent.

Much of modern AI changes the model, the data or the loss, and keeps this same line. It has a name, empirical risk minimisation: make the average loss on the data you have as small as possible.

The last column is your vocabulary for the week. An hour ago some of these words may have sounded difficult. Now each one is attached to something you have seen.
-->

---

# What if the input is an image?

<div class="terms"><span>CNN</span><span>weight sharing</span></div>

<img src="/pixels.svg" class="mx-auto" style="width:80%" alt="A small pixel drawing of a cat, a patch of it as numbers, and the same cat shifted to the right" />

<div class="cards slim">
<div class="card">

### Too many numbers
One colour photo: **150,528**.

</div>
<div class="card">

### Too many weights
One layer: **150 million**.

</div>
<div class="card">

### Position matters
Move the cat: **new inputs**.

</div>
</div>

<p class="text-center big">Can a network <b>reuse the same weights</b> everywhere in the image?</p>

<div class="author center ending">
<img src="/sushant.webp" alt="Sushant Gautam" />
<div><b>Questions? Sushant Gautam</b> <a class="li" href="https://www.linkedin.com/in/esushant" target="_blank" aria-label="Sushant Gautam on LinkedIn" title="Connect on LinkedIn"><svg viewBox="0 0 24 24"><rect width="24" height="24" rx="4" fill="#0a66c2"/><path fill="#fff" d="M5 9.5h3V19H5zM6.5 5a1.75 1.75 0 1 1 0 3.5 1.75 1.75 0 0 1 0-3.5zM10.3 9.5h2.9v1.3c.5-.9 1.6-1.6 3-1.6 2.4 0 3.1 1.5 3.1 4V19h-3v-5.2c0-1.3-.3-2.2-1.5-2.2-1.4 0-1.6 1-1.6 2.3V19h-2.9z"/></svg></a><br/><a href="mailto:sushant@simula.no">sushant@simula.no</a> · <a href="https://sushant.no">sushant.no</a> · slides: <a href="https://ml-foundations.sushant.no/">ml-foundations.sushant.no</a><br/><b style="color:#2563eb">See you again on January 4, in the afternoon sessions!</b></div>
</div>

<div class="takeaway"><span>After the tea break: <b>Anirban Ray</b>, from MLPs to convolutional networks.</span></div>

<!--
**45:54 to 47:11** · 146 words · 10 s activity

One last thought, before I hand over. Remember that a picture is just a long vector. Look at this cat. You see a cat at once. The computer gets a grid of brightness values.

A modest colour photo has about 150 thousand of them, as we saw. Connect them all to one layer of a thousand units, and you need about 150 million weights. And if the cat moves a few pixels to the right, the numbers arrive at different inputs, and the network has to learn the cat again.

So can a network reuse the same weights everywhere in the image? That idea is called weight sharing, and it gives us convolutional neural networks. I will not answer that. Anirban Ray, from IIT Delhi, will, after the tea break. Thank you, see you again on January 4 in the afternoon sessions, and enjoy your tea.
-->

---
class: roomy
---

# Go further

| Topic | Resource |
|---|---|
| Linear algebra | [3Blue1Brown: Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra) |
| Probability | [Seeing Theory](https://seeing-theory.brown.edu/) |
| ML fundamentals | [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) |
| Visual intuition | [R2D3: A Visual Introduction to ML](https://r2d3.us/visual-intro-to-machine-learning-part-1/) |
| The mathematics, in full | [Mathematics for Machine Learning](https://mml-book.github.io/) |

<p><b>Keep a copy:</b> <a href="/export" target="_blank">print these slides or save as PDF</a></p>

<!--
Untimed reference slide. Also usable as pre-reading.
-->
