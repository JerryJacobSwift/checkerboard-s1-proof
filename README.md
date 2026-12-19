# Unbounded oscillation energy on the recursive rectangular checkerboard

This repository contains the written proof and a Lean 4 formalization of the disproof of S1 for the original checkerboard.

## Statement

Start with a type-A unit square. Type A splits into two columns and three rows; type B into three columns and two rows. A child is type A if its zero-based column and row indices have even sum, and type B otherwise. Let $Q_n$ be the closed rectangles at level $n$. For every continuous $u:[0,1]^2\to[0,1]$ with $u(0,y)=0$ and $u(1,y)=1$,

$$
\sup_n \sum_{T\in Q_n}(\sup_T u-\inf_T u)^2=\infty.
$$

This asserts an unbounded supremum, not convergence to infinity. It does not prove or refute the Cannon conjecture.

## Proof and verification

- [English proof manuscript](Checkerboard-S1-Statement-and-Complete-Disproof-EN.pdf). It predates the completed Lean project; its reference to selected Lean-checked lemmas describes the manuscript stage.
- [Complete Lean 4 source and replay archive](S1-Lean-Complete-Original-Disproof.zip). See the README inside the archive. The top-level theorem is `CheckerboardS1.original_checkerboard_not_S1 : ¬ CheckerboardS1.S1`. The archived clean replay rebuilt 226 modules with Lean 4.29.0 and Mathlib 4.29.0 with warnings treated as errors. Its theorem audit reports no `sorryAx`.

Lean verification is not independent human peer review. No priority claim is made.

## Attribution

Jerry Jacob Swift developed the checkerboard research question and the idea of recording actual visits at grid-edge crossings. AI tools assisted with exploring and checking arguments, drafting the proof, and producing and verifying the Lean formalization.
