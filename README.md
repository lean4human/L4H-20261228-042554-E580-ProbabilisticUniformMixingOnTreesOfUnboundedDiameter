# Can trees of arbitrarily large diameter admit probabilistic uniform mixing?

## Original statement

For every integer $d\geq 0$, is there a finite simple undirected tree of diameter at least $d$ and a single protocol of stopped quantum walks on it that, from every vertex basis state, halts with probability one and outputs a flat state?

## Source or original work

Luke Levine, Jessy Jacob Mesapam, Benjamin Mustico, Christino Tamon, Gabriel Tucker and Hanmeng Zhan give a protocol for stars and ask how large the diameter of a tree admitting such mixing can be. They credit a measurement technique used earlier by Weichen Xie, Alastair Kay and Christino Tamon for state transfer.

## Definitions and assumptions

Let $A$ be the ordinary adjacency matrix of the tree on $n$ vertices. At each step the protocol chooses a real time $t$ and applies $\exp(-itA)$. It then either stops with the resulting state or tests one vertex $a$ with the binary projective measurement $\{|a\rangle\langle a|,I-|a\rangle\langle a|\}$. The squared norm of each projection gives its probability on a unit input. Continue with the normalized projection on the observed branch. Choices depend only on earlier outcomes. Every output of positive probability must have amplitude of modulus $1/\sqrt n$ at every vertex. No speed bound is specified.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 6. Question (a) on trees of high diameter

https://arxiv.org/pdf/2605.04414v3

Paper 6b31dc4e05bc58848664e456 / 3 / trees

SHA-256: 1d937959c4b4b5c32f6f4acd6668a65d4dde7181974ced3fbf59727d7ad2c292

Section 6, page 22, question (a) about high-diameter trees

Are there high-diameter trees with probabilistic uniform mixing?
