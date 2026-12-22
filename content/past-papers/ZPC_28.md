---
draft: false
title: ZPC 28 
author: Evariste
math: true
tags: ["past-paper"]
---
<!--more-->
------------------------------------------------------------------------

  
Please read the following instructions carefully before proceeding
further:  

1.  The test is of 2 hours. It will end *sharp* at **8:00 pm**.

2.  Relevant reading material for all the questions has been provided in
    the document itself.

3.  If you are stuck on a question that you cannot figure out, move on.
    Nothing good ever comes out of being hung up on something.

4.  Please feel free to contact the invigilators in case of any queries.

5.  We will provide hints to questions in the last hour, depending on
    the participation and responses.

6.  All the best. GL HF :)  

# Generating Functions

A (one-variable) generating function for a sequence
$a_{0}, a_{1}, a_{2}, \ldots$ is the formal power series
$a_{0}+a_{1} x+a_{2} x^{2}+\cdots$. Generating functions are useful for
solving recurrences, counting certain combinatorial objects, and even
just finding a nice formula for the generating function itself.

The classic example of a generating function identity is

$$\frac{1}{1-x}=1+x+x^{2}+x^{3}+\cdots$$

Ordinarily, we think of this as the geometric series formula, which
converges for $|x|<1$, but in the world of generating functions we are
more concerned with the coefficients of the series than with the values
of $x$.

Definition. A formal power series over the variable $x$ is simply an
expression of the form
$c_{0}+c_{1} x+c_{2} x^{2}+\cdots=\sum_{i=0}^{\infty} c_{i} x^{i}$ where
each $c_{i}$ is a complex number. ${ }^{1}$

We define addition and multiplication of formal power series as follows:

$$\begin{gathered}
\sum_{i=0}^{\infty} a_{i} x^{i}+\sum_{i=0}^{\infty} b_{i} x^{i}=\sum_{i=0}^{\infty}\left(a_{i}+b_{i}\right) x^{i} \\
\left(\sum_{i=0}^{\infty} a_{i} x^{i}\right) \cdot\left(\sum_{i=0}^{\infty} a_{i} x^{i}\right)=\sum_{n=0}^{\infty}\left(\sum_{i=0}^{n} a_{i} b_{n-i}\right) x^{n}
\end{gathered}$$

Exercise. Use the definition of formal power series multiplication to
prove that the identity

$$\frac{1}{1-x}=1+x+x^{2}+x^{3}+\cdots$$

holds when thought of as formal power series over $x$.

We also define the derivative of a formal power series by

$$\frac{d}{d x}\left(\sum_{n=0}^{\infty} a_{n} x^{n}\right)=\sum_{i=1}^{\infty} n a_{n} x^{n-1} .$$

The derivative behaves exactly like ordinary derivatives from calculus.

${ }^{1}$ We will usually, however, encounter the case where each
$c_{i}$ is an integer. Exercise. Let $F(x)$ and $G(x)$ be generating
functions (formal power series over $x$ ). Use the rules for formal
manipulation of power series to prove that the derivative satisfies:

\- $\frac{d}{d x}(F(x)+G(x))=\frac{d}{d x} F(x)+\frac{d}{d x} G(x)$

\-
$\frac{d}{d x}(F(x) G(x))=G(x) \cdot \frac{d}{d x} F(x)+F(x) \cdot \frac{d}{d x} G(x)$

\-
$\frac{d}{d x}(F(x) / G(x))=\left(G(x) \frac{d}{d x} F(x)-F(x) \frac{d}{d x} G(x)\right) / G(x)^{2}$.

Taking derivatives enables us to find new generating functions from old
ones. For instance, taking the derivative of both sides of the geometric
series formula yields

$$\frac{1}{(1-x)^{2}}=1+2 x+3 x^{2}+4 x^{3}+5 x^{4}+\cdots .$$

This, in fact, holds for $|x|<1$, which is somewhat harder to show.

# Using generating functions to solve recurrences

Suppose we wish to find an explicit formula for the $n$th Fibonnacci
number $F_{n}$, where $F_{0}=0, F_{1}=1$, and $F_{n}=F_{n-1}+F_{n-2}$
for all $n \geq 2$. Consider the generating function

$$G(x)=\sum_{n=0}^{\infty} F_{n} x^{n}$$

We can manipulate this to take advantage of the recursion: we have

$$G(x)-x G(x)-x^{2} G(x)=F_{0}+F_{1} x-F_{0} x+\sum_{n=2}^{\infty}\left(F_{n}-F_{n-1}-F_{n-2}\right) x^{n}=x .$$

Thus $G(x)=x /\left(1-x-x^{2}\right)$. Using partial fractions and
expanding each term as a geometric series, we find that

$$G(x)=\sum_{n=0}^{\infty} \frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^{n}-\left(\frac{1-\sqrt{5}}{2}\right)^{n}\right) x^{n},$$

and so
$F_{n}=\frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^{n}-\left(\frac{1-\sqrt{5}}{2}\right)^{n}\right)$.

In general, the generating function for any linear recurrence of the
form

$$A_{n}=c_{1} A_{n-1}+c_{2} A_{n-2}+\cdots+c_{k} A_{n-k}$$

can be written as a rational function of $x$, obtained by multiplying it
by the characteristic polynomial

$$1-c_{1} x-c_{2} x^{2}-\cdots-c_{k} x^{k}$$

and using the initial conditions to solve for the generating function.
We can then use partial fraction decomposition and the geometric series
formula to find an explicit formula for the $n$th coefficient.

# Exponential generating functions

The exponential generating function for the sequence
$\left\{a_{i}\right\}_{i=0}^{\infty}$ is the series
$\sum_{n=0}^{\infty} \frac{a_{n}}{n !} x^{n}$. Their product behaves
somewhat differently from that of ordinary generating functions:

$$\left(\sum_{n=0}^{\infty} \frac{a_{n}}{n !} x^{n}\right) \cdot\left(\sum_{n=0}^{\infty} \frac{b_{n}}{n !} x^{n}\right)=\sum_{n=0}^{\infty} \frac{1}{n !}\left(\sum_{k=0}^{n}\left(\begin{array}{l}
n \\
k
\end{array}\right) a_{k} b_{n-k}\right) x^{n}$$

We define $e^{x}, \sin (x)$, and $\cos (x)$ to be the exponential
generating functions shown below. Interpreting these as formal power
series, they satisfy all the trigonometric identities one would expect.

\- $e^{x}=\sum_{n=0}^{\infty} \frac{1}{n !} x^{n}$

\- $\sin (x)=\sum_{n=0}^{\infty}(-1)^{n} \frac{1}{(2 n+1) !} x^{2 n+1}$

\- $\cos (x)=\sum_{n=0}^{\infty}(-1)^{n} \frac{1}{(2 n) !} x^{2 n}$

Exercise. Using the definition of $e^{x}$ as a formal power series, show
that $e^{x} e^{y}=e^{x+y}$.

# Problems

<div class="questions">

Find the generating function for each of the following sequences, and
use it to find an explicit formula for $a_{n}$ :

Prove that: $$\sum_{\substack{i+j=n \\
i, j \geq 0}}\left(\begin{array}{c}
2 i \\
i
\end{array}\right)\left(\begin{array}{c}
2 j \\
j
\end{array}\right)=4^{n}$$

<div class="solution">

The key here is realizing that this summation is the coefficient of
$x^n$ in the multiplication of two identical generating functions for
sequences, where each term $a_n={2n \choose n}$, so the generating
function of the LHS is the square of the generating function for $a_n$.

Assuming there exists $a \in \mathbb{R}$ and $n \in \mathbb{R}$ such
that:  
$\displaystyle (1+ax)^n=\sum_{n=0}^{\infty} {2n \choose n} x^n=\sum_{n=0}^{\infty} \frac{2n!}{n!n!} x^n$  
Differentiating we get:
$\displaystyle na(1+ax)^{n-1}=\sum_{n=1}^{\infty} \frac{2n!n}{n!n!} x^{n-1}$  
Differentiating again:
$\displaystyle n(n-1)a^2(1+ax)^{n-2}=\sum_{n=2}^{\infty} \frac{2n!n(n-1)}{n!n!} x^{n-2}$  
$\implies$ $na=2$ and $n(n-1)a^2=12$ at $x=0$  
$\implies$ $a=-4$ and $n=-1/2$  
The generating function for $a_n={2n \choose n}$ is
$f(x)=\frac{1}{\sqrt{1-4x}}$ and the generating function that we require
is $f^{2}(x)=\frac{1}{1-4x}$

But $\frac{1}{1-4x}=1+4x+(4x)^2+(4x)^3+\dots$, based on which we can
show that the coefficient of $x^n$ is $4^n$

</div>

Find the number of subsets of $\{1,2, \ldots, 2000\}$, the sum of whose
elements is divisible by 5 .

<div class="solution">

[StackExchange
Answer](https://math.stackexchange.com/questions/1618420/find-the-number-of-all-subsets-of-1-2-ldots-2015-with-n-elements-such)

</div>

Let $n$ be a positive integer. Find the number of polynomials $P(x)$
with coefficients in $\{0,1,2,3\}$ such that $P(2)=n$.

<div class="solution">

[StackExchange
Answer](https://math.stackexchange.com/questions/3314422/find-the-number-of-polynomials-px-with-coefficients-0-1-2-3-such-that-p2)

</div>

Let $p$ be an odd prime. Find the number of subsets $A$ of
$\{1,2, \ldots, 2 p\}$ such that:

- $A$ has exactly $p$ elements, and

- the sum of all the elements of $A$ is divisible by $p$.

<div class="solution">

[StackExchange
Answer](https://math.stackexchange.com/questions/314788/let-p-be-an-odd-prime-number-how-many-p-element-subsets-of-1-2-3-4-ldo)

</div>

</div>

$$\square \square \square \square \square \square \square \square \square \square \square \square \square \square \square$$
