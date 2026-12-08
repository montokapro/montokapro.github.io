---
title: "Extending Domineering"
date: 2026-12-07T00:00:00Z
draft: false
math: true
---

Lately, I was loaned a copy of *Winning Ways for Mathematical Plays* and *Lessons in Play: An Introduction to Combinatorial Game Theory*. While learning about "hot games", I starting exploring the game of [Domineering](https://en.wikipedia.org/wiki/Domineering).

Domineering is interesting as a game, because taking a turn is no longer a strict disadvantage. Even though you lose by being unable to take a move, you may be able to make a move that stops your opponent from taking two moves of their own. Therefore, there are many scenarios where moving first is an advantage.

## How to Play

Gameplay follows standard play, where the first player unable to make a move loses. Given a board of squares (or equivalently, a collection of disconnected boards), players place their pieces in alternating turns. Board shapes may be irregular, and do not have to be square. Boards may be biased in one player's advantage or another based on the shape.

![domineering](a.svg#center)

Note how in the final board, a move by blue does not block a move by red.

By convention, games are played on a square board of an arbitrary size. These games quickly devolve into islands of more complex shapes.

![Chess board](https://target.scene7.com/is/image/Target/GUEST_d2506bde-7501-49da-96b7-9921f60a7370?wid=750&qlt=80#center)

You can play yourself [here](https://staff.fim.uni-passau.de/kreuzer/Spielesammlung/Spielesammlung/Domineering/index.html).

## Adding a color

Hex games are known to be indexable using a two dimensional indexing system. It is easy to shear a square and see this to be possible.

![Hex board](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTYEvrSY4x5VLVz89UVL18lef8Fejz8rxtYOCn0FdkeUHc1sTR-f5Z_bkE&s=10#center)

While in domineering the moves are only orthogonally adjacent in a grid, on a hex board there are now three axis by which to make moves. I'll color the pieces that can be placed on the new axis green.

![extended domineering](b.svg#center)

Note that in the last board, green's move takes away an option for both itself and blue, but not red.

There is not an obvious game value for these boards. The value of these boards is dependent on how the Domineering rules are extended.

## Variants

How might one use the new axis on which moves can be played?

### 3 players, each player plays on a distinct axis

The most obvious extension is to add a new player. These games can be hard to evaluate advantage, because players may choose to form coalitions or even be forced into king-making scenarios. 

### 3 players, two players are on a team

We can remove the ambiguity of coalitions by fixing the coalitions at the start of the game. A coalition loses as soon as one of its players loses.

### 2 players, one player may play on the new axis

We can also play this game with only two players, and give one player the option of placing one of two colors on their turn. This a pretty large advantage for that player, but a disfavorable starting board can compensate for this.

### 2 players, both may play on the new axis

A less biased two player variant would be to allow both the blue and red players place green tiles on their turn in lieu of a blue or red tile respectively. Green tiles would act like the green branches of Hackenbush in that they are impartial, but note how above we were able to construct board states like "first player wins" even without the addition of green pieces.

## Resources

After writing this post, I discovered this wonderful [video explanation](https://www.youtube.com/watch?v=eKBcIrqL8SU) on Domineering by *Mostly Mental*. I was having quite a bit of trouble internalizing the concept of temperature and they cover it excellently here. I may even understand it enough to write about it in the future.