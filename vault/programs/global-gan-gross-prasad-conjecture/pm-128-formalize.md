---
id: "pm-128-formalize"
type: step
program: "global-gan-gross-prasad-conjecture"
title: "Formalize Global Gan–Gross–Prasad Conjecture (Fixed-Representation Form) in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 10
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/global-gan-gross-prasad-conjecture/#step-pm-128-formalize"
tags:
  - agihome/step
  - agihome/program/global-gan-gross-prasad-conjecture
  - agihome/status/verified
---

# Formalize Global Gan–Gross–Prasad Conjecture (Fixed-Representation Form) in Lean 4

Program: [[programs/global-gan-gross-prasad-conjecture/index|Global Gan–Gross–Prasad Conjecture (Fixed-Representation Form)]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Global Gan–Gross–Prasad Conjecture (Fixed-Representation Form): For every number field F, let E be F, a quadratic extension, or F×F, and let W⊂V be a nondegenerate relevant pair with form sign epsilon, split W-perp, and epsilon*(-1)^dim(W-perp)=-1; a two-dimensional orthogonal V or W is required to be nonsplit. Use exactly the groups, covers, Bessel/Fourier–Jacobi representation nu and auxiliary data of Gan–Gross–Prasad Section 23, and R of Section 24, including the skew-hermitian character mu and its matching inverse twist in R. For every irreducible tempered representation pi occurring with multiplicity one in the cuspidal automorphic spectrum, Conjecture 24.1 asserts: the global period F(nu) is nonzero on pi if and only if Hom_H(F_v)(pi_v,nu_v) is nonzero for every place v and L(pi,R,1/2) is nonzero. Quantification is over all data permitted there, including relevant orthogonal, hermitian, symplectic/metaplectic and skew-hermitian cases. This is the fixed-representation equivalence, not the refined period identity or packet-existence formulation.

## Dependencies

### Unlocks

- [[programs/global-gan-gross-prasad-conjecture/task_d2c01aedf06ed1a0|Lean: epsilon-hermitian relevant pairs]]
- [[programs/global-gan-gross-prasad-conjecture/task_cb10c2fd4b86d059|Parametric schema statement of GGP 24.1]]
- [[programs/global-gan-gross-prasad-conjecture/task_7a666f2783424f25|Lean: SO(n+1) x SO(n) Bessel case over adeles, concrete]]
- [[programs/global-gan-gross-prasad-conjecture/dec_41814760128f|Decompose: Lean: epsilon-hermitian relevant pairs]]
- [[programs/global-gan-gross-prasad-conjecture/pm-128-frontier|Map barriers, subcases & attack frontier for Global Gan–Gross–Prasad Conjecture (Fixed-Representation Form)]]
- [[programs/global-gan-gross-prasad-conjecture/task_c3569d1d83aefdde|Inventory Mathlib support for GGP objects]]
- [[programs/global-gan-gross-prasad-conjecture/task_75311131bd824b74|Choose a definition of L(pi,R,1/2)]]

<!-- agihome:end -->

## Notes
