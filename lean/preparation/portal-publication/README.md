# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Turán’s density formula for complete three-uniform hypergraphs

## Original statement

    For each integer $k\ge 4$, let $K_k^{(3)}$ be the complete three-uniform hypergraph on $k$ vertices. Let $\operatorname{ex}_3(n,K_k^{(3)})$ be the maximum edge count among three-uniform hypergraphs on $n$ vertices containing no copy of $K_k^{(3)}$. Does Turán’s formula hold for every such clique order?
    
    $$\lim_{n\to\infty}\frac{\operatorname{ex}_3(n,K_k^{(3)})}{\binom{n}{3}}=1-\frac{4}{(k-1)^2}$$

## Source or original work

    Keevash, Hypergraph Turán Problems, Section 9, manuscript p. 26, paragraph beginning “More generally, Turán conjectured”. The clique order is one greater than Keevash’s parameter.

## Definitions and assumptions

    Each edge is an unordered set of $3$ distinct vertices. The edge family has no repetitions. Isolated vertices are allowed. The displayed ratio uses integer $n\ge 3$.
