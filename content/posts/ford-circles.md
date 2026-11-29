---
title: "Ford Circles"
date: 2026-11-27T00:00:00Z
draft: false
math: true
---

I'd like to highlight the Ford circles, mostly because the geometric connections are so fun! Most of this post will be links to other resources, because there are some great ones out there.

Notice how the arcs pass through where the circles meet. If you open this svg in a new tab, you can hover over circles to see this more clearly.

![circles](https://upload.wikimedia.org/wikipedia/commons/0/0f/Comparison_Ford_circles_Farey_diagram.svg?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=original#center)

This [website](https://www.cut-the-knot.org/proofs/fords.shtml) was helpful in understanding the relationship.

![cut the knot proof](https://www.cut-the-knot.org/proofs/ford1.gif#center)

> Consider a straight line to serve as an x-axis in the plane. For any rational number (and a point on x-axis) $\frac{p}{q}$, draw a circle of diameter $\frac{1}{q^2}$ directly above the point $\frac{p}{q}$. Some of these circles touch, some do not. If two circles corresponding to fractions $\frac{a}{b}$ and $\frac{c}{d}$ touch then the circle corresponding to the mediant fraction $\frac{a+c}{b+d}$ is tangent to them both.

[Wolfram](https://mathworld.wolfram.com/FordCircle.html) explains exactly why and how arcs pass through where the circles meet.

![test](https://mathworld.wolfram.com/images/eps-svg/FordCirclesIntersection.svg#center)

> If $h_1/k_1$, $h_2/k_2$, and $h_3/k_3$ are three consecutive terms in a Farey sequence, then the circles $C(h_1,k_1)$ and $C(h_2,k_2)$ are tangent at
> $$\alpha_1 = \left(\frac{h_2}{k_2} - \frac{k_2}{k_1(k_1^2 + k_2^2)},\, \frac{k_1^4 + k_2^4}{2k_1^2 k_2^2 (k_1^2 + k_2^2)}\right) \tag{4}$$
> 
> and the circles $C(h_2,k_2)$ and $C(h_3,k_3)$ are tangent at
> $$\alpha_2 = \left(\frac{h_2}{k_2} + \frac{k_3}{k_2(k_2^2 + k_3^2)},\, \frac{k_2^4 + k_3^4}{2k_2^2 k_3^2 (k_2^2 + k_3^2)}\right) \tag{5}$$

I guess I shouldn't be surprised at this point but Conway popped up when researching this topic. He wrote about this in his book *The Book of Numbers*.