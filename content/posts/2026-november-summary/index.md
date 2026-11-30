---
title: "November 2026 Summary"
date: 2026-11-30T00:00:00Z
draft: false
math: true
---

This month I took time off to research and learned quite a bit in the process.

Each week had new challenges. I'll pull the rough timeline from memory, but I'm mostly aiming for narrative over chronological consistency here.

## Week 1: Research

The first couple days were about getting tooling set up. I spent a day or two learning Lean and LaTeX. I then started looking into Hackenbush, and n-player games. After some due diligence, I reached out on [Math Stack Exchange](https://math.stackexchange.com/questions/5153169/are-n-player-hackenbush-games-well-trodden-research-territory) to see whether my research area was open enough for study.

I am grateful to Mark Spindler for his kind and thoughtful reply, and was encouraged that with diligence I could find a novel area of study. I skipped town with as many pages of research as I could print with limited access to paper.

## Week 2: Finding traction

After reading a large number of papers, I found examples that suggested that even with novel approaches like lexicographic player preferences, solving n-player problems would be too difficult. I still wanted to express the full range of rationals through combinatorial game theory, so I limited myself to two player games with unequal numbers of turns.

I attended a virtual games seminar to connect with the community and learn from them. I was quite happy I was able to understand the seminar, with very little experience under my belt. Many concepts were less than a day old since I had seen them. I connected with the author and was again floored by his kindness.

I figured I should be able to move from conjecture to at least a partial proof soon, and then I could engage with an online community and solicit feedback.

## Week 3: The pivot

Alas, I never made it this far. Brute-forcing showed me counterexamples, and my hypothesis was disproven.

By this point I had committed to a post a day to hone my LaTeX skills. Of course, I was a week behind by the time I had a website up to post in, so I stretched myself to come up with two or three novel ideas a day. If I wasn't going to invent math in four weeks, I'd make it more digestible.

I ended up rediscovering some common knowledge along the way, like Christoffel words. This felt like when I discovered the Fibonacci triangle and sum of odd numbers as a child, only to learn about them afterward. It is both validating and discouraging.

Around this time LLMs started posting hundreds of new proofs at a regular cadence. It seemed to me that the best way to contribute back to mathematics was not to invent wholly novel concepts, but to refine and communicate existing concepts better.

## Week 4: The wrap up

My focus shifted away from combinatorial game theory to various number trees, like the Stern-Brocot tree. Along the way I found other interesting trees for which I have not found in the literature. There may yet be something worth publishing here.

I found Euclid's game, which did connect the full scope of rationals to combinatorial game theory, but in a different manner than I had been pursuing.

My local math club was quite encouraging when I shared my results, including my failures. Having people who care how you failed and what you learned is incredibly valuable. They were able to supply me with many more leads to chase from other fields.

I ended up going back to work earlier than expected, due to unusual circumstances. Despite the extra leads I was given, I have a lot of material to cover that will extend past this month.

## The future

I cannot keep up my current pace of a novel concept a day, so I'll need to scale back to weekly posts or so. As I return to work I am expanding the blog to cover more software engineering topics, as they are relevant day to day.

I also developed a terminal application that explores trees from many different perspectives. It extends Stern-Brocot and Calkin-Wilf trees with inverses, and allows the users to traverse two similar trees in a way that likely hasn't been done before. It connects and extends the rational, dyadic rational, matrix, Christoffel, and surreal representations for each of these trees.

This was an excellent tool for my own exploration, but not for others. I intend to rewrite it as a static website and give it an approachable UX.

![demo](demo.gif#center)