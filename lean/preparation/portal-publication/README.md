# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Can trees of arbitrarily large diameter admit probabilistic uniform mixing?

## Original statement

    For every integer $d\geq 0$, is there a finite simple undirected tree of diameter at least $d$ and a single protocol of stopped quantum walks on it that, from every vertex basis state, halts with probability one and outputs a flat state?

## Source or original work

    Luke Levine, Jessy Jacob Mesapam, Benjamin Mustico, Christino Tamon, Gabriel Tucker and Hanmeng Zhan give a protocol for stars and ask how large the diameter of a tree admitting such mixing can be. They credit a measurement technique used earlier by Weichen Xie, Alastair Kay and Christino Tamon for state transfer.

## Definitions and assumptions

    Let $A$ be the ordinary adjacency matrix of the tree on $n$ vertices. At each step the protocol chooses a real time $t$ and applies $\exp(-itA)$. It then either stops with the resulting state or tests one vertex $a$ with the binary projective measurement $\{|a\rangle\langle a|,I-|a\rangle\langle a|\}$. The squared norm of each projection gives its probability on a unit input. Continue with the normalized projection on the observed branch. Choices depend only on earlier outcomes. Every output of positive probability must have amplitude of modulus $1/\sqrt n$ at every vertex. No speed bound is specified.
