---
author: Anish Ghosh
title: "Quantum Optimal Control — Racing the Clock by Splitting It"
date: 2026-03-12
image: "/img/blog/Quantum Control Pulse to Qubit Gate.png"
categories: ["Mathematics", "Computing"]
description: How quantum gates become an optimal control problem, and how time-parallel multiple shooting makes them faster to design.
math: true
---

Quantum computations are usually written as sequences of gates. On real hardware, though,
every gate is a carefully shaped **control pulse** played on the qubits.

Quantum optimal control designs those pulses directly, so that the hardware carries out the
gate we want in less time and with fewer errors.

<!--more-->

{{< math.inline >}}
{{ if or .Page.Params.math .Site.Params.math }}
<!-- KaTeX -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.11.1/dist/katex.min.css" integrity="sha384-zB1R0rpPzHqg7Kpt0Aljp8JPLqbXI3bhnPWROx27a9N0Ll6ZP/+DiW/UqRcLbRjq" crossorigin="anonymous">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.11.1/dist/katex.min.js" integrity="sha384-y23I5Q6l+B6vatafAwxRu/0oK/79VlbSz7Q9aiSZUvyWYIYsd+qj+o24G5ZU2zJz" crossorigin="anonymous"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.11.1/dist/contrib/auto-render.min.js" integrity="sha384-kWPLUVMOks5AQFrykwIup5lo0m3iMkkHrD0uJ4H5cjeGihAutqP0yW0J6dpFiVkI" crossorigin="anonymous" onload="renderMathInElement(document.body);"></script>
{{ end }}
{{</ math.inline >}}

### The Control Problem

For q coupled qubits, the evolution of the system is described by a unitary matrix U(t) of size
n = 2<sup>q</sup>, which satisfies the Schrödinger equation

$$
\dot U(t;\alpha) = -i H(t;\alpha) U(t;\alpha), \qquad U(0;\alpha) = I.
$$

The Hamiltonian H = H<sub>s</sub> + H<sub>c</sub>(t; α) has two parts: the system Hamiltonian H<sub>s</sub>, fixed by the
hardware, and the control Hamiltonian H<sub>c</sub>, which is where the pulses enter. Each pulse is built
from B-splines on carrier waves, and its coefficients α are what we get to choose.

The goal is to pick α so that at the final time T the evolution matches a target gate V. We
measure how far we are from it with the gate infidelity

$$
\min_{\alpha} \quad J_V\big(U(T;\alpha)\big), \qquad
J_V(U) = \frac{1}{n}\lVert U \rVert_F^2 - \frac{1}{n^2}\big\lvert \operatorname{tr}(V^{\dagger} U) \big\rvert^2 .
$$

If this looks familiar, it should. It is the same structure as in the
[previous post on PDE-constrained optimization](/blog/pde-constrained-optimization/):
the state is U, the control is α, and the constraint is a differential equation, here the
Schrödinger equation. So the gradient comes from the adjoint method: one forward solve in time,
then one adjoint solve backward in time.

### Why It Is Expensive

The matrix U grows as 2<sup>q</sup>, so every extra qubit doubles its size. Each gradient needs a forward
and a backward integration over thousands of time steps, and the optimizer needs many gradients.
Worse, time integration is sequential: step n + 1 cannot start until step n is done.

### Splitting Time: Multiple Shooting

Petersson, Günther and Chung [1] came up with a way to break that sequential chain: a
time-parallel multiple-shooting method for quantum optimal control. The interval [0, T] is split into M windows, and
each window gets its own starting state W<sup>m</sup>. Now every window can be integrated at the same time
on a different processor. A penalty term pulls the end of each window onto the start of the next:

$$
P(\alpha, W) = J_V\big(U^M(T)\big) + \frac{\mu}{2} \sum_{m=1}^{M-1} \lVert U^m(t_m) - W^m \rVert_F^2 .
$$

The optimizer (L-BFGS) then updates the controls α and the window states W together, and at
convergence the windows join up into one continuous evolution.

### What We Changed

Our work builds on the method of Petersson, Günther and Chung [1]. Their method advances every
window with the implicit midpoint rule. We keep their multiple-shooting formulation and advance it
by changing how time is integrated:

- **Higher-order time integration.** Each window is advanced with an s-stage Gauss–Legendre
  implicit Runge–Kutta method of order 2s. The coupled stage equations are decoupled by
  diagonalizing the Runge–Kutta matrix, so each step becomes s independent linear solves.
- **Coarse-to-fine time grids.** Far from the optimum the controls are inaccurate anyway, so
  accurate integration buys little. We start on a coarse grid and double the number of steps
  each time the objective drops below a threshold.
- **A GPU implementation.** For fixed controls the Schrödinger equation is linear, so all time
  steps can be solved at once before their starting states are known. This gives one
  propagator per step, which is then applied in order, forward for the state and backward for
  the adjoint:

$$
U_{n+1} = \Phi_n U_n, \qquad \Lambda_n = \Phi_n^{\dagger} \Lambda_{n+1}.
$$

The payoff is large. On quantum Fourier transform gates, the higher-order methods finish on far
coarser grids: for the 3-qubit QFT, GL3 and GL4 need 512 time steps where the implicit midpoint
rule needs 65,536. For the 4-qubit QFT, the serial optimizer takes 10.7 hours; the time-parallel
version on 128 CPU ranks takes 22 minutes, and a single NVIDIA A100 GPU takes about 20 seconds.

### Where This Leaves Us

This is joint work with Dr. Daniel R. Reynolds and my advisor, Dr. Mohammadhossein
Mohammadisiahroudi. The method, results and code are on the project page:
[https://theory-code.com/QuantumTPMS/](https://theory-code.com/QuantumTPMS/). A multi-node GPU
version is under construction, and the arXiv writeup will be added soon, so keep checking back.

### References

1. N. A. Petersson, S. Günther, and S. W. Chung, *A time-parallel multiple-shooting method for large-scale quantum optimal control*, 2024.
