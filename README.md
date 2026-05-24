
# P-Curve & Z-Curve Bias Auditor

Automated forensic detection of p-hacking and evidential value across massive systematic review datasets.

## The Bottleneck
Traditional meta-analyses use Egger's test or funnel plots to detect publication bias. However, these methods are easily confounded by study heterogeneity and cannot detect "p-hacking" (researchers tweaking analyses until p < 0.05).

## The Solution
This tool provides an automated pipeline for generating P-curves and Z-curves for any given meta-analytic dataset. 
* **P-Curve:** Analyzes the distribution of statistically significant p-values. A right-skewed curve indicates true evidential value, while a flat or left-skewed curve (bunching around p=0.049) is a statistical fingerprint of p-hacking.
* **Z-Curve:** Estimates the expected discovery rate (EDR) versus the observed discovery rate (ODR).

A critical forensic layer for the Sentinel/Overmind validation suite.

