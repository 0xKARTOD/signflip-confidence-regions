# Confidence regions for a mean from sign-flipped residuals

Code for the numerical results of the paper

> R. Zinovev. *Confidence regions for a mean from sign-flipped residuals.* Preprint, 2026.

The paper studies confidence regions for the mean of a random vector in R^K, built from sign-flipped residuals, when the coordinates have an unknown dependency structure and K may be much larger than the number n of observations. The notebook `ABR_tests.ipynb` computes the thresholds compared in the paper (the raw resampled quantile t_raw, the threshold t_ABR of Arlot, Blanchard and Roquain, the fixed-point threshold c* and its studentized version, Bonferroni t-intervals and the Gaussian multiplier bootstrap) and produces Tables 1 and 2, Figures 1, 3, 4 and 5 and the other numbers in the text that come from a computation.

### 1. Table 1

Under the three-point law of Theorem 3.2 the rejection probability of t_raw can be computed exactly by going through all 2^n sign patterns. We count the patterns with integers, so ties at the quantile are handled exactly and the table contains no simulation error.

### 2. Figure 1 and Appendix A

The data are i.i.d. normal with K = 1, and the question is whether t_raw keeps its level in this simplest case. Given the direction of the residual vector the rejection probability is a t tail, so only the direction has to be simulated. The curves use all 2^n patterns for n up to 16 and 9999 random patterns for n from 12 to 30, and the section also evaluates the two lower bounds drawn in the figure, from Proposition A.2 and Theorem 3.3.

### 3. Appendix C

How far is c* from the smallest threshold whose region contains the exact region? For K = 1 that threshold is computed exactly. For larger K we only get a lower bound, from a local search over the vertices of the cube, and the section prints its ratio to c* over 500 samples.

### 4. Section 6

A short computation of the Markov bound on P(c* > f) for K = 1000, which needs no simulation.

### 5. Figure 3

Rejection probabilities of all thresholds. Panel (a) is exact, for i.i.d. observations with values in {-1, 0, 1}, and takes about an hour and a half because every n from 10 to 200 is computed. Panels (b) to (d) are simulated: Gaussian rows of which five have a ten times larger standard deviation, skewed (centered exponential) coordinates, and i.i.d. Gaussian rows with K = 100.

### 6. Figure 4

Widths of the regions, measured by the median ratio of each threshold to the oracle quantile, as n grows with K = 100 and as K grows with n = 50. Panel (c) takes coordinates with standard deviations between 0.1 and 10 and compares the intervals from c* and from the studentized threshold.

### 7. Figure 5

Power and FWER of the step-down procedures for n = 50 and K = 1000, against the effect size in (a) and against the proportion of false hypotheses in (b) and (c). Besides the procedures based on c*, t_ABR and the multiplier bootstrap, the figure shows the uncentered test, Holm's procedure with t-tests and an oracle that knows the covariance.

### 8. Number of random patterns

For n = 16 all 2^16 patterns can still be used, so we can see how much c* and its level change when it is computed from 199, 999 or 9999 random patterns instead, as a numerical counterpart of Proposition 7.5.

### 9. t_ABR with the tuning of Arlot et al.

In their simulations Arlot et al. take delta = 0.1 rather than delta = 1/n. This section repeats the widths of Figure 4(a) and the power and FWER of Figure 5(a) at effect size 5 with their tuning. It uses functions from Section 7, so run that section first.

### 10. Table 2

Two laws not covered by Figures 3 and 4, with K = 100 and n from 10 to 100: equicorrelated coordinates with symmetric heavy tails (t distribution with 3 degrees of freedom, scaled to unit variance) and Gaussian rows in ten independent blocks of ten coordinates with correlation 0.8 within a block. The section prints the rejection probabilities of all thresholds and their median ratios to the oracle quantile, which here is itself estimated from 20000 samples of the same law, and these numbers form Table 2 of Section 9.
