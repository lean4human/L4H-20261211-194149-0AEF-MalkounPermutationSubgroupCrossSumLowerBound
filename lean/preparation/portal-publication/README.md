# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Malkoun’s lower-bound question for two permutation subgroups

## Original statement

    For a nonnegative integer $n$, let $G$ and $K$ be subgroups of the symmetric group $S_n$ on $\{1,\ldots,n\}$. For a complex Hermitian positive semidefinite $n\times n$ matrix $H=(h_{ij})$, define
    
    $$f_{G,K}(H)=\sum_{\sigma\in G}\sum_{\tau\in K}\prod_{i=1}^{n} h_{\sigma(i),\tau(i)}.$$
    
    For every $n$ and every pair $G,K$, does there exist a real constant $c>0$ depending only on $n,G,K$ such that the following holds for every such matrix $H$?
    
    $$\operatorname{Re}\bigl(f_{G,K}(H)\bigr)\ge c\prod_{i=1}^{n}h_{ii}.$$

## Source or original work

    Malkoun, “Do these cousins of permanents satisfy the following inequality?”, MathOverflow, question 456248. Posted October 11, 2023, and last edited October 14, 2023 (UTC). Adapted from the post under CC BY-SA 4.0.

## Definitions and assumptions

    Hermitian symmetry makes each $h_{ii}$ real. When $n=0$, both groups consist of the identity and each empty product equals $1$, so $c=1$ works.
