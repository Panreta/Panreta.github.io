---
layout: post
title: 'Understanding gradient descent by partial differential equation.'
date: 2026-11-12 13:30
description: "The origin of care divergence and why it has such property."
tags: [Machine Learning, Reinforcement Learning,Artificial Intelligence]
categories: Optimization
tabs: true
---

# Gradient Descent


we formulate the concept of gradient descent.

$$
x_{t+1} = x_t - \eta_t \nabla f(x_t) \tag{1}
$$

## 1. Calculus View

By the definition of directional derivative: $f : \mathbb{R}^n \rightarrow \mathbb{R}$, $x, d \in \mathbb{R}^n$, $t > 0$,

$$
f'(x; d) = \lim_{t \rightarrow 0^+} \frac{f(x + t d) - f(x)}{t}.
$$

Want to find $d^\ast$ such that

$$
f(x + t d^\ast) > f(x + t d) \Rightarrow \frac{f(x + t d^\ast) - f(x)}{t} > \frac{f(x + t d) - f(x)}{t} \overset{t \rightarrow 0}{\Rightarrow} f'(x; d^\ast) > f'(x; d) \Rightarrow \langle \nabla f(x), d^\ast \rangle > \langle \nabla f(x), d \rangle.
$$

Notice $\langle \nabla f(x), d \rangle \leqslant \|\nabla f(x)\| \, \|d\|$, taking equality iff $\nabla f(x) \parallel d \Rightarrow d^\ast \parallel \nabla f(x)$.

Then choosing the negative gradient direction is the fastest descent direction for convex function!


## 2. Descent Lemma

Define $L$-smooth function:

$$
\|\nabla f(x) - \nabla f(y)\|_\ast \leqslant L \|x - y\|, \tag{2}
$$


If we want to solve:

$$
\min_{y} \; f(x_t) + \langle \nabla f(x_t), y - x_t \rangle + \frac{L_t}{2} \|x_t - y\|^2, \tag{3}
$$

we can get $\nabla f(x_t) - L(x_t - y) = 0 \Rightarrow y = x_t - \dfrac{\nabla f(x_t)}{L_t}$, where $L_t \geqslant L$ is the stepsize.

## 3. Gradient Flow

Consider solving the trajectory:

$$
\frac{dx_t}{dt} = -\nabla f(x_t). \tag{4}
$$

Giving the LHS a discrete form, we get

$$
\frac{x_{t + \Delta t} - x_t}{\Delta t} = -\nabla f(x_t) \Rightarrow x_{t + \Delta t} = x_t - \Delta t \cdot \nabla f(x_t).
$$

## 4. Vanilla Gradient and the Improvement

Consider the result of some ML algorithms to be $x_t \in \mathbb{R}^n$, $t$ is for time step, and choose $f : \mathbb{R}^n \rightarrow \mathbb{R}$ to be the differentiable loss function. Since we want the loss function to decrease over time, which is

$$
\frac{df(x_t)}{dt} \leqslant 0 \Rightarrow 0 \leqslant \left\langle -\nabla f(x_t), \frac{dx_t}{dt} \right\rangle \leqslant \|-\nabla f(x_t)\| \left\| \frac{dx_t}{dt} \right\|.
$$

The Cauchy–Schwarz inequality takes equality iff:

$$
\frac{dx_t}{dt} = -\eta \nabla f(x_t). \tag{5}
$$

Use $\eta = 1$, $x_{t+1} - x_t = -\gamma \nabla f(x_t)$, which is the vanilla gradient descent.


We think about:

$$
\underbrace{\frac{d^2 x_t}{dt^2}}_{a} + \lambda \frac{dx_t}{dt} = -\nabla f(x_t), \quad \lambda > 0, \tag{6}
$$

we find both (5) and (6) have the same fixed point $x_t = 0$.

Intuitively, Newton's 2nd law is about force and acceleration, which is also the 2nd derivative of displacement. So this equation can be explained by N2 with a damping force.

Using central differences, we get $O(\gamma^2)$ precision:

$$
\frac{x_{t+1} - 2x_t + x_{t-1}}{\gamma^2} + \lambda \frac{x_{t+1} - x_{t-1}}{2\gamma} = -\nabla f(x_t). \tag{7}
$$

Choose $v_{t+1} = x_{t+1} - x_t$, we get:

$$
v_{t+1} = \frac{\frac{1}{\gamma^2} - \frac{\lambda}{2\gamma}}{\frac{1}{\gamma^2} + \frac{\lambda}{2\gamma}} v_t - \frac{\nabla f(x_t)}{\frac{1}{\gamma^2} + \frac{\lambda}{2\gamma}} \tag{8}
$$

Choose $\beta := \dfrac{\frac{1}{\gamma^2} - \frac{\lambda}{2\gamma}}{\frac{1}{\gamma^2} + \frac{\lambda}{2\gamma}}$, $\alpha = \dfrac{1}{\gamma^2} + \dfrac{\lambda}{2\gamma}$:

$$
\begin{cases}
v_{t+1} = \beta v_n - \alpha \nabla f(x_t), \\
x_{t+1} = v_{t+1} + x_t.
\end{cases} \tag{9}
$$

This is also GD with Momentum.

> **Remark 1.** We can see MGD has step $\gamma \approx \sqrt{\alpha}$. Since $\gamma \ll 1 \Rightarrow \sqrt{\alpha} > \alpha$. So MGD has more precision but also a larger step.

> **Remark 2.** Consider $\gamma \rightarrow 0$, $\sqrt{\alpha} \rightarrow \gamma$, $\beta \approx 1 - \frac{\lambda \sqrt{\alpha}}{2} \approx 1 - \lambda \sqrt{\alpha}$. Since it's quite small, the $0.5$ is not necessary.
>
> Also, finding the closed form $\gamma(\alpha)$ and putting it back into $\beta$ gives the same result.

### Nesterov Momentum

Apart from the explicit form, we also have an implicit form for the discretization:

$$
\frac{x_{t+1} - 2x_t + x_{t-1}}{\gamma^2} = -\lambda \frac{x_t - x_{t-1}}{\gamma} - \nabla f\left(\frac{x_{t+1} + x_t}{2}\right), \tag{10}
$$

Still by $v_{t+1} = x_{t+1} - x_t$, $\beta = 1 - \lambda\gamma$, $\alpha = \gamma^2$:

$$
\begin{cases}
v_{t+1} = \beta v_t - \alpha \nabla f\left(\dfrac{x_{t+1} + x_t}{2}\right) \approx \beta v_t - \alpha \nabla f\left(\dfrac{x_t + \beta v_t + x_t}{2}\right), \\
x_{t+1} = x_t + v_{t-1}.
\end{cases} \tag{11}
$$

Back to the implicit form, numerically it will be unconditionally stable.
