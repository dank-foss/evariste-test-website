---
draft: false
title: SPT 15 
author: Evariste
math: true
tags: ["past-paper"]
---
<!--more-->
# GEOMETRY

1.  Let $n \geq 3$ be an integer. Determine the minimum number of points
    one has to mark inside a convex n-gon in order for the interior of
    any triangle with its vertices at vertices of the n-gon to contain
    at least one of the marked points

# ALGEBRA

1.  What is the greatest integer not exceeding the sum
    $\Sigma_{n=1}^{1599}{\frac{1}{\sqrt{n}}}$?

2.  if $a_1 + a2 + \cdots a_n = 1$ then prove that the sum of their
    squares is $\geq 1/n$ (Note to self: cauchy schwarz:
    $(1.a + 1.b)^2 <= (1 + 1) (a^2 + b^2)$)

# NUMBER THEORY

1.  Find all functions $f: \mathbb{N} \rightarrow \mathbb{N}$ such that
    for all $n$, $f(n) + 2f(f(n)) = 3n + 5$

2.  Find all solutions to the naturals $x^{x+y} = y^{y-x}$

3.  Suppose that $n$ is a positive integer such that
    $\frac{1}{x} + \frac{1}{y} = \frac{1}{n}$ has 2005 (x,y) ordered
    pair solutions. Prove that n is a perfect square

4.  For how many values of $n$ is $n(4n+1)$ a perfect square?

# PIGEONHOLE PRINCIPLE

1.  Each cell of an 8×8 chess board is filled with a 0 or a 1. Prove
    that if we compute thesums of the numbers in each row, each column,
    and in each of the two diagonals, then wewill get at least three
    sums that are equal.

    <div class="center">

    Solution: There are 18 sums, and they can be any of the nine numbers
    0 to 8. Ifthere are no three equal sums, each possible sum from 0 to
    8 must occur exactly twice.Suppose without loss of generality that a
    total of 8 appears in a row (it cannot appearon a diagonal, as then
    there is only one possible way to get a sum of 0, namely the
    otherdiagonal). Then the sum of the numbers in any column or
    diagonal is at least 1, so thetwo sums of 0 must be in the rows as
    well, and consequently the other sum of 8 mustappear in a row
    too.Since there are two rows with just 0s in them, no column or
    diagonal can add up to 7,and similarly no column or diagonal can add
    up to 1. Hence these sums must occur inthe rows as well, and all the
    other sums must occur in the columns or diagonals.Now there are four
    rows which together contain exactly two 1s (the rows summing to
    0,and the rows summing to 1), and similarly four rows that together
    contain exactly twozeros. Therefore there must be at least four
    columns that contain four 0s and four 1s,giving a sum of 4 each.
    This completes the proof.

    </div>

Old questions

1.  For $n>1$, consider an n × n chessboard and place pieces at the
    centres of different squares. With 2n chess pieces on the board,
    show that four pieces among them form the vertices of a
    parallelogram

2.  The set $\{1,2,3,\dots,16\}$ is partitioned into three sets. Prove
    that one of the subsets contains some numbers $x$, $y$, and $z$ (not
    necessarily distinct) such that $x+y=z$.

# SEQUENCES

Old questions

1.  For an infinite sequence $<a_{ij}>$,
    $\displaystyle\sum_{i=1}^{\infty}\sum_{j=1}^{\infty} a_{ij}$ is not
    always equal to
    $\displaystyle\sum_{j=1}^{\infty}\sum_{i=1}^{\infty} a_{ij}$

2.  A sequence of positive integers $<a_{n}>$ is defined as follows.
    $a_{1}$ is an arbitrary positive integer, and for $n \ge 1$,
    $a_{n+1}=a_{n}/5$ if $a_{n}$ is divisible by 5, and
    $a_{n+1} = \left\lfloor a_{n}\sqrt{5} \right\rfloor$ if $a_{n}$ is
    not divisible by 5. Prove that eventually, the sequence will be
    strictly increasing

3.  Given are the positive integers $a_{0},\dots,a_{100}$ such that
    $a_{1} > a_{0}$, $a_{2} = 3a_{1} - 2a_{0}$,
    $a_{3} = 3a_{2} - 2a_{1}$,$\dots$,$a_{100} = 3a_{99} - 2a_{98}$.
    Prove that $a_{100} > 299$.

# COMBINATORICS

1.  Show that the number of ways of stacking coins in the plane so that
    the bottomrow consists ofnconsecutive coins is Cn

## Old questions

1.  Give a **combinatorial** proof that $$\begin{aligned}
        (n-k)\binom{n}{k} = n\binom{n-1}{k}
        
    \end{aligned}$$ (Note to self: no algebraic proofs allowed)

2.  How many bit strings of length 10 contain either five consecutive 0s
    or five consecutive 1s?

3.  Find the number of ways to tile a $2 \times n$ grid with
    $l \times k$-sized rectangles $(l \leq 2)$ (you may leave the answer
    in terms of matrices and determinants).

# MISCELLANEOUS

1.  You pick up a meter stick with 100 ants on it. Each ant walks
    $1 \, \text{cm/s}$ toward an end of the stick, and it reverses
    direction any time it encounters another ant. Prove that after $100$
    seconds, all ants have fallen off the stick.

Old questions

1.  Let $ABCD$ be a quadrilateral with an inscribed circle. Prove that
    $AB+CD=AD+BC$

2.  Prove that for positive integers $a$,$b$ and $c$,
    $\frac{b}{a+c} + \frac{c}{b+a} + \frac{a}{c+b} \geq \frac{3}{2}$

3.  For any quadrilateral with sides $a$, $b$, $c$ and $d$,
    $\frac{a^{2}+b^{2}+c^{2}}{d^{2}} \geq \frac{1}{3}$

4.  Prove that every convex polyhedron has at least two faces with the
    same number of sides.
