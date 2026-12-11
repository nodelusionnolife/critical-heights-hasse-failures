# Formal verification map

Lean 4.19.0; mathlib commit c44e0c8ee63ca166450922a373c7409c5d26b00b.
All nine source modules were rebuilt together on 11 December 2026. The 58
reported declarations depend only on propext, Classical.choice, and Quot.sound
(or subsets). The two warnings in an earlier module concern unused variables.

## New module: HasseCutoffProofs

| Paper argument | Lean declarations |
| --- | --- |
| Proposition 5.1 / Section 5.1: finite-population weighted bound gives the failure probability for a sufficiently negative gate, and the upper excess tail | finite_markov, weighted_gate_tail, weighted_excess_tail, weighted_gate_probability |
| Proposition 5.1: the weighted first moment bounds every positive integer-order moment of the logarithmic excess, with explicit factorial/log(2) constant | log_positive_moment, actual_excess_moment, finite_excess_moment |
| Section 5.2: pointwise positive and two-sided log-count comparison | count_upper_error, count_two_sided_error |
| Section 5.2: if no legal retained subset removing at most k primes exists, either the high-prime count exceeds k or the low-product budget fails | deletion_dichotomy |
| Section 5.3: a common retained product bound controls every support subset | simultaneous_product_budget |
| Section 5.2: coordinate restriction by r linear functionals loses at most r dimensions; existence of a complementary subspace with the required dimension budget | coordinate_loss, complement_dimension |
| Section 5.2: a divisible element of the dual-isogeny kernel lifts from source 2-torsion | divisible_dual_kernel_lift |
| Section 5.2: an injection into an elementary quotient admits an additive retraction of the entire group; simultaneous linear lifts via a single section | group_retraction_of_quotient_injection, simultaneous_linear_section |

The finite-population theorems prove implications from specified weighted or
deterministic bounds; they do not claim to prove the analytic estimates that
supply those bounds. The isogeny, cited Pell theorem, analytic sieve, and
asymptotic probabilistic limits remain the mathematical proofs in the paper.
The proof map distinguishes those inputs from the formalized deductions.

The previous eight modules check descent identities and inequalities, the
Pell algebra, covariance calculations and deterministic inversion.
