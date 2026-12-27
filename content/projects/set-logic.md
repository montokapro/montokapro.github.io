---
title: "Set Logic Boolean Algebra"
date: 2026-12-21T00:00:00Z
draft: false
math: true
---

I've had success encoding boolean logic in json using [existential graphs](https://en.wikipedia.org/wiki/Existential_graph#Alpha). I'd like to share my approach here.

## What are existential graphs?

The most intuitive explanation I can give is that existential graphs use NAND n-ary operators to expression propositional logic. You mave have heard that NAND gates are universal - they are powerful enough to represent all computation. Traditionally we think of NAND gates as binary operators. We understand that they are powerful, but recognize that computation is impractical when restricted to binary NAND gates. The insight I'd like to share today is that n-ary NAND operators go beyond binary NAND operators, in that they are not only powerful but efficient.

![Pierce alpha graphs](https://thumb.wikimedia.org/wikipedia/commons/thumb/2/29/PeirceAlphaGraphs.svg/1280px-PeirceAlphaGraphs.svg.png?utm_source=en.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail)

The above diagram shows how statements (or terms) P and Q can be nested within contexts to represent boolean expressions. We don't need to stop at two statements. `PQRS` represents `P` and `Q` and `R` and `S`, and is only true when all of those are true. "Conjuction" means AND-ing statements together, and "disjunction" means OR-ing terms together.

## Query Schema

Okay, that's great and all, but why is this abstract nonsense useful? We can explore an example to demonstrate.

This approach extends to arbitrary schemas and databases, but for the sake of demonstration let's say we want to query against the English dictionary for matching words. Say we have a query language with the following terms:

```
{
  'type': 'and',
  'value': Array<Term>
}

{
  'type': 'or',
  'value': Array<Term>
}

{
  'type': 'not',
  'value': Term
}

{
  'type': 'begins_with'
  'value': string
}

{
  'type': 'ends_with'
  'value': string
}
```

Three of these terms support boolean operations and reference other terms. We can compose these like the following:

```
{
  'type': 'or',
  'value': [
    {
      'type': 'and',
      'value': [
        {
          'type': 'begins_with'
          'value': "pre"
        },
        {
          'type': 'not'
          'value': {
            'type': 'begins_with'
            'value': "prep"
          }
        }
      ]
    },
    {
      'type': 'ends_with'
      'value': "end"
    }
  ]
}
```

This query would return words like "present", "prepend", and "append, but not "prepare" or "petunia". It's rather verbose though.

What if we accepted `Array<Term>` as a `Term` itself? Perhaps we could get rid of a term. Let's remove the "and" term.

```
Array<Term>

{
  'type': 'or',
  'value': Array<Term>
}

{
  'type': 'not',
  'value': Term
}

{
  'type': 'begins_with'
  'value': string
}

{
  'type': 'ends_with'
  'value': string
}
```

This does make our query a little bit smaller, but there is room to do better. Honestly, this is highly unsatisfying.

```
{
  'type': 'or',
  'value': [
    [
      {
        'type': 'begins_with'
        'value': "pre"
      },
      {
        'type': 'not'
        'value': {
          'type': 'begins_with'
          'value': "prep"
        }
      }
    ],
    {
      'type': 'ends_with'
      'value': "end"
    }
  ]
}
```

What if we took inspiration from existential graphs, and all arrays were terms like `nand`? We could then support all boolean operations.


```
Array<Term>

{
  'type': 'begins_with'
  'value': string
}

{
  'type': 'ends_with'
  'value': string
}
```

Now this is a good bit shorter, and _substantially_ shorter when we remove the whitespace.

```
[
  [
    {
      'type': 'begins_with'
      'value': "pre"
    },
    [
      {
        'type': 'begins_with'
        'value': "prep"
      }
    ]
  ],
  [
    {
      'type': 'ends_with'
      'value': "end"
    }
  ]
]
```

## Optimization

By itself, this approach reduces JSON payload sizes across the wire. But the bigger payoffs come when you add optimizations. If your query language is exposed in some form to users, then you can be assured that they will duplicate terms, or add terms that can never be true. These terms can be eliminated before ever touching a database or being sent across the wire.

Let's start with an expression to optimize

```
[
  [
    [
      {
        'type': 'begins_with'
        'value': "pre"
      },
      {
        'type': 'begins_with'
        'value': "pre"
      }
    ]
  ],
  [
  ]
]
```

### Duplicate terms

It should be fairly obvious that if we treat arrays as sets, then we can remove duplicate terms. 

```
[
  [
    [
      {
        'type': 'begins_with'
        'value': "pre"
      }
    ]
  ],
  [
  ]
]
```

### Double negation elimination

Any double nested term "A" means "not not A". We can remove the layers of wrapping.

```
[
  {
    'type': 'begins_with'
    'value': "pre"
  },
  [
  ]
]
```

### Bottoming out

Any term AND-ed with "not true" is "not true". `[]` means "not true" because we are NAND-ing nothing. We can keep remove any adjacent terms.

```
[
  [
  ]
]
```

### Further inequalities

Optionally, you can go further with other types of terms. Consider the following expression:

```
[
  [
    {
      'type': 'begins_with'
      'value': "pre"
    },
    {
      'type': 'begins_with'
      'value': "prep"
    }
  ]
]
```

"prep" is more specific than "pre", so AND-ing the two terms is equivalent to the "prep" term alone.

```
{
  'type': 'begins_with'
  'value': "prep"
}
```

In fact, the above are derivable from this optimization (with some nuance for double negation at the outermost layer). If `A <= B`, then `[A, B, ...] = [B, ...]`. We can eliminate extra terms this way.

## In practice

I have found that users love to generate inefficient queries that can be massively simplified by these optimization. The query language we applied this pattern to was substantially more complicated, and yet the benefits were large. For the non-trivial queries that could be optimized, we saw 95% size reductions and overall query times reduced by 20% due to the high cost of json processing and elimination of unnecessary database pressure.

There is a bit of nuance in measurement here, in that we deployed a less comprehensive change before this which was several thousands of lines more code and gave 90% of the benefit. However, this subsequent approach reduced our max JSON payload size by an additional 33%. It removed all of the added code, and replaced thousands of lines of additional legacy code with just a few hundred lines. Because this approach was significantly simpler, a coworker then built upon this for even more optimization.

This effort significantly expanded the range of queries we we able to accept. Many queries users had been attempting but errored now began processing.

## Show me the code

I've implemented this patten both in Ruby and in Scala. The concept is simple enough to port to any language. A robust Scala implementation, with extensive test coverage, exists [here](https://github.com/montokapro/signed-algebra/tree/main).

You may use this library directly, but the patterns themselves are more important. This library acted as a sort of rigor check, in the same way as you might use TLA+. This Scala code is more verbose than is strictly necessary, so that I can squeeze extra performance and test against the cats algebra library. Usually query planning time is minimal compared execution time, so you may not need this tuning. I wrote a more concise version of the implementation in Ruby, which was plenty sufficient. You might even consider only porting the [JSON serialization](https://github.com/montokapro/signed-algebra/blob/main/src/main/scala/montokapro/algebra/instances/signedTree.scala#L103-L138), if the optimizations are unnecessary for your use case.

If you've like to see more optimizations in practice, I have a fairly human-readable test suite where I cover in depth examples like [this one](https://github.com/montokapro/signed-algebra/blob/main/src/test/scala/montokapro/algebra/TreeSpec.scala#L78-L83). Here the terms are numbers for brevity, but the pattern extends to complex use cases.

There exists an extensive, concise, and rigorous property-based test suite [here](https://github.com/montokapro/signed-algebra/blob/main/src/test/scala/montokapro/algebra/TreeSuite.scala). You will need knowledge of category theory to understand it, so I recommend it only to the most studious of you. Luckily you need none of this to implement or copy the existential graph pattern yourself!