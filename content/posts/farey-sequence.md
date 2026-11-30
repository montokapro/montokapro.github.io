---
title: "Farey Sequence"
date: 2026-11-29T00:00:00Z
draft: false
math: true
---

I realize now that I have never mentioned the Farey sequence in this blog, despite it popping up frequently in almost every topic I have discussed here.

Often the Farey sequence is limited to the interval $0$ to $1$, as seen here in this diagram.

![Farey](https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41598-021-99545-w/MediaObjects/41598_2021_99545_Figi_HTML.png#center)

## Stern-Brocot

The reason why I have not covered the Farey sequence independently is that the Stern-Brocot tree describes this sequence.

![Stern-Brocot](https://upload.wikimedia.org/wikipedia/commons/3/37/SternBrocotTree.svg?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=original#center)

Observe that an in-order traversal of the Stern-Brocot tree visits all positive reduced fractions in strictly increasing order, and the left subtree below $\frac{1}{1}$ contains all reduced rationals in $(0, 1)$. The left subtree is therefore called a Farey tree. The Stern-Brocot tree naturally extends the Farey tree, which is why I find it more useful.

## Ford circles

If we review the Ford circle diagram from an earlier post, we can see that every iteration that adds new tangent circles between existing ones, we extend to another Farey sequence as well. 

![ford circle](https://upload.wikimedia.org/wikipedia/commons/0/0f/Comparison_Ford_circles_Farey_diagram.svg?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=original#center)

## Continued Fractions

We also haven't covered continued fractions yet. Continued fractions of the form below correspond to paths down the Stern-Brocot tree:

$$
a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cdots}}
$$

The shorthand for this formulation is:

$$
[a_0; a_1, a_2, \cdots]
$$

Here, $a_0$ is a non-negative integer and $a_1, a_2, \dots$ are positive integers. A value represented by a continued fraction is $R^{a_0 - 1} L^{a_1} R^{a_2} \cdots$, alternating direction after each run, with the final run shortened by one when the expansion terminates.

Neighboring fractions in a Farey sequence have one as an ancestor of the other, so their expansions share a long common prefix.
