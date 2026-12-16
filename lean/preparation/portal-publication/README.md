# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Unconditional containment of Arthur Merlin languages in the second existential level

## Original statement

    Is $\mathrm{AM}\subseteq\Sigma_2^P$ unconditionally? For every Arthur–Merlin language $L$, must there be a deterministic polynomial time predicate $V$ and a polynomial length $m$ such that $$x\in L\iff\exists u\in\{0,1\}^{m(|x|)}\ \forall v\in\{0,1\}^{m(|x|)}\ V(x,u,v)=1?$$

## Source or original work

    Dan Gutfreund, Ronen Shaltiel and Amnon Ta-Shma set out this goal in Section 8.3 of their 2003 paper. The bibliography in the 2007 Open Problem Garden entry by Ronen Shaltiel and Christopher Umans marks the conference version as the original source.

## Definitions and assumptions

    Use binary languages and uniform deterministic polynomial time predicates. In $\mathrm{AM}$ Arthur sends uniform random bits, then Merlin sends a witness. Acceptance means that some witness works for those coins. The acceptance probability is at least $2/3$ on members and at most $1/3$ on nonmembers. Both strings have polynomial length.
