# ACS Liver Injury Risk Calculator

Web-based calculator for estimating the probability of in-hospital liver injury in patients with acute coronary syndrome.

Live calculator: https://lusophia582-tech.github.io/acs-liver-injury-risk-calculator/

Model equation:

```text
logit(P) = -3.489 - 0.805×NSTEMI - 1.269×unstable angina
           + 0.001×CK + 0.095×D-dimer + 0.993×Killip II
           + 1.434×Killip IV + 0.724×alcohol-use history
```

For research use. Independent external validation is required before routine clinical application.
