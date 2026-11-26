# Confidence regions for a mean from sign-flipped residuals

Code for the numerical results of the paper

> R. Zinovev. *Confidence regions for a mean from sign-flipped residuals.* Preprint, 2026.

The paper studies confidence regions for the mean of a random vector in R^K, built from sign-flipped residuals, when the coordinates have an unknown dependency structure and K may be much larger than the number n of observations. The notebook `ABR_tests.ipynb` computes the thresholds compared in the paper (the raw resampled quantile t_raw, the threshold t_ABR of Arlot, Blanchard and Roquain, the fixed-point threshold c* and its studentized version, Bonferroni t-intervals and the Gaussian multiplier bootstrap) and produces Figures 1 to 4 and the other numbers in the text that come from a computation. Its sections follow the order of the paper and are described below.

### 1. Section 3.2 of the paper

Under the law of Theorem 3.2 (m observations equal to ±1 with random signs, the others zero) the rejection probability of t_raw can be computed exactly by going through all 2^n sign patterns. We count the patterns with integers, so ties at the quantile are handled exactly and the numbers quoted after Theorem 3.2 contain no simulation error.

### 2. Figure 1

The data are i.i.d. normal with K = 1, and the question is whether t_raw keeps its level in this simplest case. Given the direction of the residual vector the rejection probability is a t tail, so only the direction has to be simulated. The curves use all 2^n patterns for n up to 16 and 9999 random patterns for n from 12 to 30, and the section also evaluates the lower bound of Theorem 3.3 drawn in the figure.

### Helper functions

Functions for sign patterns and for c* with the max-norm, used in notebook section 6 below.

### Settings of Section 9

The common settings of the simulation study in Section 9 of the paper (alpha = 0.05, the identity and 1999 random sign patterns, correlation 0.5) and the functions that compute the thresholds, used in notebook sections 3 to 7.

### 3. Figure 2

Rejection probabilities of all thresholds. Panel (a) is exact, for i.i.d. observations with values in {-1, 0, 1}, and takes about an hour and a half because every n from 10 to 200 is computed. Panels (b) to (d) are simulated: Gaussian rows with K = 10 of which five have a ten times larger standard deviation, skewed (centered exponential) coordinates, and i.i.d. Gaussian rows with K = 100.

### 4. Figure 3

Widths of the regions, measured by the median ratio of each threshold to the oracle quantile, as n grows with K = 100 and as K grows with n = 50. Panel (c) takes coordinates with standard deviations between 0.1 and 10 and compares the intervals from c* and from the studentized threshold.

### 5. Figure 4

Power and FWER of the step-down procedures for n = 50 and K = 1000, against the effect size in (a) and against the proportion of false hypotheses in (b) and (c). Besides the procedures based on c*, t_ABR and the multiplier bootstrap, the figure shows the uncentered test, Holm's procedure with t-tests and an oracle that knows the covariance.

### 6. Number of random patterns

For n = 16 all 2^16 patterns can still be used, so we can see how much c* and its level change when it is computed from 199, 999 or 9999 random patterns instead, as a numerical counterpart of Proposition 7.5.

### 7. t_ABR with the tuning of Arlot et al.

In their simulations Arlot et al. take delta = 0.1 rather than delta = 1/n. This section repeats the widths of Figure 3(a) and the power and FWER of Figure 4(a) at effect size 5 with their tuning. It uses functions from notebook section 5, so run that section first.

Every section sets its own random seed, so the printed numbers and the files `fig1.pdf`, `fig2.pdf`, `fig3.pdf` and `fig4.pdf` (Figures 1 to 4 of the paper) are reproduced exactly. A full run takes about two hours on a laptop.
