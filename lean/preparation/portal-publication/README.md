# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Fewer than two thirds of n squared moves reverse n piles of two cards

## Original statement

    For every $n\ge2$, the order of the $n$ piles $\{1,1\},\dots,\{n,n\}$ can be reversed with fewer than $2n^2/3$ moves; in particular $a(n)<2n^2/3$.

## Source or original work

    Martin Strehler, arXiv 2612.11309 version 1, Section 1, citing Hiro Ito, Junichi Teruyama and Yuichi Yoshida.

## Definitions and assumptions

    Cards are named by their starting pile, so pile $i$ starts as $\{i,i\}$ and must end as $\{n+1-i,n+1-i\}$. A move exchanges a card $x$ of pile $i$ with a card $y\ne x$ of pile $i+1$, and $a(n)$ is the least number of moves that reverse the order of the $n$ piles.
