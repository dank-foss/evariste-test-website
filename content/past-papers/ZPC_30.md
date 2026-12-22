---
draft: false
title: ZPC 30 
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

**Note:** We will only be working with simple undirected graphs (graphs
which do not contain duplicate edges or self-loops).

# Graphs

A graph can be defined as a pair $G=(V,E)$.

The elements of the set $V$ are called the *vertices* of the graph, and
the elements of the set $E$ are called the *edges* of the graph. Every
element of $E$ is a 2-element subset of $V$.

The following are examples of graphs, represented both diagrammatically
and in notation,

<figure>

<figcaption>Graph <span
class="math inline"><em>G</em> = (<em>E</em>, <em>V</em>)</span> where
<span class="math inline"><em>E</em> = {1, 2, 3}</span><br />
and <span
class="math inline"><em>V</em> = {{1, 2}, {2, 3}, {3, 1}}</span></figcaption>
</figure>

<figure>

<figcaption>Graph <span
class="math inline"><em>G</em> = (<em>V</em>, <em>E</em>)</span> where
<span
class="math inline"><em>V</em> = {<em>a</em>, <em>b</em>, <em>c</em>, <em>d</em>}</span>
and <span
class="math inline"><em>E</em> = &#123;&#123;<em>a</em>, <em>d</em>}}</span></figcaption>
</figure>

Note that vertices of a graph may also be unlabeled:

<figure>

<figcaption>A graph without labels.</figcaption>
</figure>

If we want to represent this graph formally, we can simply assign our
own labels to nodes.

As we can see, graphs are useful in scenarios where we need to represent
a set of objects with a sense of between some pairs of those objects.

We could, for example, make a graph whose vertices are the set of people
at a party, and an edge between two vertices could represent pairs of
people who already know each other.

Now we come to a popular area of research in graph theory, graph
colorings.

# Graph colorings

A *coloring* of a graph $G=(V,E)$ is a mapping $f:V \rightarrow C$ where
$C$ is a set of symbols or objects known as *colors*, where any two
vertices sharing an edge must not be mapped to same *color*. More
formally, for all $\{v_1, v_2\} \in E, f(v_1) \neq f(v_2)$.

Let’s consider an example.

Suppose we have a group of $n$ students sitting in a circle. We want to
assign each student a *team*, **red** (denoted by $R$) or **blue**
(denoted by $B$), such that no two students sitting next to each other
share the same team.

For any given $n$, we can represent this scenario as a graph; more
specifically $C_n$, the **circular graph** with $n$ nodes.

Consider $n=8$.

<figure>

<figcaption>A 2-coloring of the graph <span
class="math inline"><em>C</em><sub>8</sub></span>.</figcaption>
</figure>

The $n=2k$ (even cycles) case is quite easy. We simply color one node
red or blue, and keep filling all adjacent nodes with the opposite
color.

**However, when $n = 2k+1$ (odd cycles), it is actually impossible to
make a valid coloring using 2 colors.**

<figure>

<figcaption>There exists no 2-coloring of graph <span
class="math inline"><em>C</em><sub>3</sub></span>.</figcaption>
</figure>

As we can see in the figure above, an odd cycle of length 3 cannot be
colored using 2 colors.

**Convince yourself that no odd cycle can have a coloring with 2
colors.**

However, all odd cycles can be colored using 3 colors. Let’s introduce
another color, $G$. An odd cycle of length 5 can be colored using $R$,
$B$ and $G$ as follows,

<figure>

<figcaption>A 3-coloring of graph <span
class="math inline"><em>C</em><sub>5</sub></span>.</figcaption>
</figure>

# Chromatic Number

The minimum number of colors required to make a valid coloring of a
graph $G$ is called the **chromatic number** of $G$, often denoted as
$\chi(G)$.

As we have seen, graphs of type $C_{2k+1}$ (odd cycles) have chromatic
number 3 ($\chi(C_{2k+1}) = 3$ for all $k$) and graphs of type $C_{2k}$
(even cycles) have chromatic number 2 ($\chi({C_{2k}}) = 2$ for all
$k$).

For example, consider the complete graph on $n$ vertices, $K_n$, in
which all pairs of nodes have an edge between each other.

$K_5$ is illustrated below:

<figure>

<figcaption>The complete graph of 5 vertices, <span
class="math inline"><em>K</em><sub>5</sub></span>.</figcaption>
</figure>

Graphs of type $K_n$ have chromatic number $n$, because all the nodes
need to be of different colors.

**Note that if a graph can be colored using $k$ colors, it can also be
colored using $k+1$ or $k+2$ (and so on) colors, because using all
colors in the set of colors is not mandatory. Each node must have at
least one color, so we cannot go lower than the chromatic number.
Therefore, every valid $k$-coloring of a graph is also a valid
$l$-coloring where $l>k$**.

# Chromatic Polynomials

What if we were given a graph $G$, and we wanted to construct a function
which gives us the number of $k$-colorings of $G$ for any given $k$?

Turns out we have a solution to this, called the **chromatic
polynomial** of the graph $G$.

The chromatic polynomial $p_G(\lambda)$ is a polynomial function in
$\lambda$: $$\begin{gathered}
    p_G(\lambda) = \lambda^n + a_1 \lambda^{n-1} + a_2\lambda^{n-2} + \cdots + a_n
\end{gathered}$$

where $p_G(k)$ is the number of valid $k$-colorings of the graph $G$.

Consider the example of $E_n$, the graph with $n$ nodes and *no edges*.
What is the chromatic polynomial of this graph?

Suppose we have $k$ colors. Each node has $k$ choices of colors
independent of each other, since there are no edges. So the number of
$k$-colorings of $E_n$ is $k^n$.

So, the chromatic polynomial for $E_n$ is
$p_{E_n}(\lambda) = \lambda^n$.

Now, consider the opposite of this graph, the complete graph $K_n$ which
we discussed earlier. **The chromatic polynomial of the complete graph
$K_n$ is:** $$\begin{gathered}
    p_{K_n}(\lambda) = \lambda(\lambda - 1)(\lambda - 2)\cdots(\lambda - n + 1)
\end{gathered}$$

Here’s how we came up with the chromatic polynomial of $K_n$:

- Since for $k=1,2,\cdots,n-1$ there are no valid colorings, those $k$
  must be zeroes of the polynomial.

- Suppose $k \geq n$. Suppose we color the first node with color $c_1$
  with $\lambda$ choices. Then, the next node must be colored $c_2$ with
  $\lambda - 1$ choices, and so on, which gives us the expression above
  that *happens to have* numbers from 1 to $n-1$ as its zeroes.

We’ll also look at a more formal and objective way to calculate the
chromatic polynomial of a graph in the upcoming section.

**Make sure you understand everything by this point, ok? I know it’s a
lot to take in if you have never dabbled in graph theory, but feel
encouraged to ask a coordinator anything you’re unsure about. After all,
the point is to learn something and have fun doing it!**

# Deletion-Contraction Algorithm

The deletion-contraction algorithm is an algorithm to compute the
chromatic polynomial of a given graph.

Before we cover the formula, we need to introduce 2 new graph
operations, **edge deletion** and **edge contraction**.

## Edge deletion

Suppose $G = (V, E)$ is a graph with a non-empty edge set. Let $e \in E$
be an edge of the graph $G$. The deletion $(G - e)$ is defined as the
graph $G = (V, E - e)$.

Essentially, we are removing the edge $e$ from the graph without
affecting any other edges.

<figure>

<figcaption>On the left: Graph <span
class="math inline"><em>K</em><sub>4</sub></span>. On the right: <span
class="math inline">(<em>K</em><sub>4</sub> − {3, 4})</span>. (To be
painfully precise: {3,4} is not contained in the edge set of the right
graph.)</figcaption>
</figure>

## Edge contraction

Suppose $G = (V, E)$ is a graph with a non-empty edge set. Let $e \in E$
be an edge of the graph $G$. The contraction $(G \backslash e)$ can be
seen as the two vertices $v_1$ and $v_2$ connected by the edge into one
vertex as follows:

1.  The edge ${v_1, v_2}$ is removed from the edge set.

2.  Any edge $e'$ where $v_2 \in e'$ is converted to
    $((e' - \{v_2\}) \cup v_1)$.

3.  The node $v_2$ is removed from the graph.

<figure>

<figcaption>On the left, an arbitrary graph <span
class="math inline"><em>G</em></span>. On the right, <span
class="math inline">(<em>G</em> ∖ {3, 4})</span>. Nodes 3 and 4 are
merged into 4.</figcaption>
</figure>

## Statement of the Deletion-Contraction Algorithm

Suppose we need to calculate the chromatic polynomial of a graph
$G = (V, E)$.

If $E(G) = \emptyset$, then $G$ is the empty graph of $\abs{V}$
vertices, and its chromatic polynomial is
$p_G(\lambda) = \lambda^{\abs{V}}$.

Otherwise, we inductively calculate the chromatic polynomial of $G$ as
follows:

$$\begin{gathered}
    p_G(\lambda) = p_{G - e}(\lambda) - p_{G \backslash e}(\lambda)
\end{gathered}$$

Where $e$ is any edge in $G$.

## Intuition behind the formula

- Any valid coloring of $G$ is a valid coloring of $(G - e)$ (convince
  yourself why.)

- The only colorings of $(G-e)$ which are not valid in $G$ are the
  colorings of $(G \backslash e)$, when the color of $v_1$ and $v_2$ is
  the same in $G - e$. (convince yourself why.)

# Problems

<div class="questions">

Given graph $G$ below:

<figure>

</figure>

Prove the following by induction on $n$:

Prove that for any $n \geq 4$, two non-isomorphic graphs of $n$ nodes
(graphs which cannot be the same if you rename the nodes) may have the
same chromatic polynomial. (An explicit construction of both graphs is
enough, you do not need to prove that they are not isomorphic.)

Suppose you already know the chromatic polynomial of a graph with $n$
nodes, and its coefficients are stored in an array of size $n+1$. Write
an algorithm to compute the chromatic number of the graph in
$O(n \log n)$ time (you don’t need to be too formal but there should be
no ambiguity.)

The *Mycielskian* $\text{My}(G)$ of a graph $G = (V, E)$ is defined as
follows:

- Let $V = \{v_1, v_2 \cdots v_n\}$ and $E = \{e_1, e_2, \cdots e_m\}$.

- Let $W_1 = \{w_1, w_2 \cdots w_n\}$ (a new vertex set of size $n$)

- Let
  $E_1 = \bigcup_{e = \{v_i, v_j\} \in E}(\{\{v_i, w_j\}, \{w_i, v_j\}\})$

- Let $W_2 = \{x\}$ (another new vertex set of size 1)

- Let $E_2 = \{\{w_i, x\} | w_i \in W_1\}$

- $\text{My}(G) = (V \cup W_1 \cup W_2, E \cup E_1 \cup E_2))$

What can you say about $\chi(\text{My}(G))$ if you know $\chi(G)$? State
the relation between both and reason why (again, no need to be too
formal).

</div>

$$\square \square \square \square \square \square \square \square \square \square \square \square \square \square \square$$
