---
title: "Loop Around Stern-Brocot"
date: 2026-11-28T00:00:00Z
draft: false
math: true
---

I'd like to demonstrate a loop around the Stern-Brocot tree extended with inverses. You can explore this for yourself using my tool, but I figure it is a bit easier to see laid out in one place.

We will loop between the identity matrix and its inverse.

$$ I = \begin{pmatrix}1&0\\0&1\end{pmatrix} \quad -I = \begin{pmatrix}-1&0\\0&-1\end{pmatrix} $$

Even though $-I$ is a reflection of $I$, note that both project to $1$! In topology, this is called a [cover](https://en.wikipedia.org/wiki/Covering_space).

$$
rational(I) = \frac{1 + 0}{0 + 1} = 1 \quad rational(-I) = \frac{-1 + 0}{0 + -1} = 1 
$$

I leave the discovery of other matrices that project to $1$ as an exercise to the reader.

## A roadmap

As a reminder, the following matrices allow us to navigate the extended Stern-Brocot tree.

$$
L = \begin{pmatrix}
1 && 0 \\
1 && 1
\end{pmatrix} \quad
R = \begin{pmatrix}
1 && 1 \\
0 && 1
\end{pmatrix} \quad
L^{-1} = \begin{pmatrix}
1 && 0 \\
-1 && 1
\end{pmatrix} \quad
R^{-1} = \begin{pmatrix}
1 && -1 \\
0 && 1
\end{pmatrix}
$$

There are many ways to form a loop like this, so I'll just present a path I found interesting.

### $I \to -I$

On the way there we will pass through positive rationals, as well as zero and infinity.

| Step | Multiply by | Matrix | Rational |
|---|---|---|---|
| 0 | | $$\begin{pmatrix}1&0\\0&1\end{pmatrix}$$ | $$\frac{1}{1}$$ |
| 1 | $R$ | $$\begin{pmatrix}1&1\\0&1\end{pmatrix}$$ | $$\frac{2}{1}$$ |
| 2 | $L^{-1}$ | $$\begin{pmatrix}0&1\\-1&1\end{pmatrix}$$ | $$\frac{1}{0}$$ |
| 3 | $R$ | $$\begin{pmatrix}0&1\\-1&0\end{pmatrix}$$ | $$\frac{1}{-1}$$ |
| 4 | $L^{-1}$ | $$\begin{pmatrix}-1&1\\-1&0\end{pmatrix}$$ | $$\frac{0}{-1}$$ |
| 5 | $R$ | $$\begin{pmatrix}-1&0\\-1&-1\end{pmatrix}$$ | $$\frac{-1}{-2}$$ |
| 6 | $L^{-1}$ | $$\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$$ | $$\frac{-1}{-1}$$ |

### $-I \to I$

On the way there we will pass through negative rationals, as well as zero and infinity.

| Step | Multiply by | Matrix | Fraction |
|---|---|---|---|
| 6 | | $$\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$$ | $$\frac{-1}{-1}$$ |
| 7 | $R^{-1}$ | $$\begin{pmatrix}-1&1\\0&-1\end{pmatrix}$$ | $$\frac{0}{-1}$$ |
| 8 | $L$ | $$\begin{pmatrix}0&1\\-1&-1\end{pmatrix}$$ | $$\frac{1}{-2}$$ |
| 9 | $R^{-1}$ | $$\begin{pmatrix}0&1\\-1&0\end{pmatrix}$$ | $$\frac{1}{-1}$$ |
| 10 | $L$ | $$\begin{pmatrix}1&1\\-1&0\end{pmatrix}$$ | $$\frac{2}{-1}$$ |
| 11 | $R^{-1}$ | $$\begin{pmatrix}1&0\\-1&1\end{pmatrix}$$ | $$\frac{1}{0}$$ |
| 12 | $L$ | $$\begin{pmatrix}1&0\\0&1\end{pmatrix}$$ | $$\frac{1}{1}$$ |

## Double cover

Because $I$ and $-I$ behave identically to matrix multiplications when projecting to a rational, we consider this relationship a *double cover*.

Another famous double cover is the mapping $\text{SU}(2) \to \text{SO}(3)$. This shows up in quantum mechanics frequently, like how particles take two full rotations to return to their original state. But it also shows up in real world geometry, in ways you can test yourself.

![belt trick](https://i.redd.it/hod985ec1kic1.gif#center)