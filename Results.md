## Plan Modification Fluence Comparison

Table 7 summarizes the comparison between the planned fluence and exit detector-based de-convolved measured fluence for each TomoPhant plan modification.  In the first column, the unmodified plan exit detector fluence was compared to the machine agnostic planned fluence from the patient archive.  The mean and standard deviation difference across all open leaves/projections is reported.  In each remaining column, the modified exit detector result was compared to the machine agnostic fluence with the same modification applied (leaf 32/42 open, 2/4% random reduction in leaf open times) as during plan delivery.

<b>Table 7. Difference between modified planned fluence and de-convolved measured fluence (mean ± standard deviation)</b>

| Plan | Unmodified | Leaf 32 Open | Leaf 42 Open | Random -2%  | Random -4% |
|------|------------|--------------|--------------|-------------|------------|
| Plan_01 | 0.27% ± 1.11% | -0.09% ± 1.03% | 0.03% ± 1.64% | 0.56% ± 2.48% | -0.83% ± 2.67% |
| Plan_03 | -0.28% ± 1.33%  | 0.10% ± 1.69% | 0.37% ± 2.17% | -0.69 ± 3.34% | -0.86% ± 2.82% |
| Plan_05 | -0.62% ± 1.96% | -0.53% ± 1.45% | -0.40% ± 2.74% | -0.62% ± 2.64% | -1.17% ± 2.42% |

In addition, a graphical comparison for the leaf 42 open test plan is provided in Figure 9.  

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_leaf42openfluence.png)
<b>Figure 9. TomoPhant Plan_01 unmodified fluence (top), modified fluence with leaf 42 open (middle), and Static Couch QA de-convolved measured fluence (bottom)</b>

## Plan Modification Dose Comparison

Next, Table 8 summarizes the comparison between the a priori planned dose and a posteriori adjusted dose computed by the tool.  In the first column, the unmodified plan exit detected-based adjusted dose is compared to the original planned dose.  In each remaining column, the modified exit detector-based adjusted dose is compared to the original planned dose re-calculated given the known plan modification. 

<b>Table 8. 3%/3mm global gamma pass rate between modified planned dose and adjusted dose</b>

| Plan | Unmodified | Leaf 32 Open | Leaf 42 Open | Random -2%  | Random -4% |
|------|------------|--------------|--------------|-------------|------------|
| Plan_01 | 100.0% | 99.1% | 99.1% | 98.9% | 97.3% |
| Plan_03 | 100.0% | 98.7% | 97.2% | 98.1% | 96.6% |
| Plan_05 | 100.0% | 99.2% | 98.6% | 97.6% | 96.8% |

An example of the transverse planar doses through the target for the Plan_01 leaf 42 open test, and associated gamma index, is shown in Figure 10.  If the tool could perfectly predict the intentional modification, these dose volumes would be identical.  The gamma pass rate for all voxels greater than 20% of the maximum dose is reported for each comparison, using a global 3%/3mm criterion. 

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_leaf42opendose.png)
<b>Figure 10. A priori planned dose with leaf 42 open (left), a posteriori adjusted dose (middle), and 3%/3mm gamma for Plan_01</b>

## Ion Chamber Comparison

Table 9 lists the difference between the adjusted dose reported by the tool and ion chamber measurements for each unmodified TomoPhant plan.  Each column represents a different ion chamber placed at different IEC-x positions along the mid-plane of the phantom.  These ion chamber positions are identical to the standard ion chamber positions used during TomoTherapy Treatment System commissioning.  Positions between -1.5 cm and +10 cm are within the target, while the others are in low dose regions.

<b>Table 9. Difference between adjusted dose and ion chamber measurement at various IEC-x positions along TomoPhantom</b>

| Plan | -10.5cm  Dose | -1.5cm Dose | 2.0cm Dose | 6.0cm Dose | 10.0cm Dose | 12.0cm Dose |
|------|---------------|-------------|------------|------------|-------------|-------------|
| Plan_01 | -1.49% | 1.24% | 1.13% | 0.16% | 0.61% | 1.90% |
| Plan_03 | -1.50% | 1.20% | 1.83% | 1.67% | 0.80% | 1.52% |
| Plan_05 | -0.81% | 0.21% | 1.23% | 1.26% | 1.49% | 0.41% |

## Delta4 Comparison

Finally, Table 10 summarizes tool and Delta4 DQA results for each patient test case.  In the first two columns, the mean dose difference and 3%/3mm gamma comparison between the adjusted dose calculated from the exit detector measurement and the planned dose is reported.  In the last two columns, the Delta4 median dose difference and 3%/3mm gamma comparison between the Delta4 diode measurements and planned DQA dose is reported.  It should be noted that the exit detector-based comparison is comparing all voxels greater, while the Delta4 is only comparing the difference for each diode in the orthogonal 2D planes.  Therefore, although the differences are not directly comparable as an indication of the accuracy between the two methods, the comparison shows how similar analysis metrics can be applied between the two DQA systems.

<b>Table 10. Comparison between Static Couch QA and Delta4 absolute dose and gamma index statistics</b>

| ID | Type | Mean Dose Diff  | Gamma Pass | Delta4 Median Diff | Delta4 Gamma Pass |
|----|------|-----------------|------------|--------------------|-------------------|
| A | Head and Neck | -0.16% | 100.0% | -0.3% | 99.9% |
| B | Head and Neck | 0.84% | 100.0% | 0.6% | 100.0% |
| C | Prostate | -0.55% | 100.0% | -0.6% | 100.0% |
| D | Head and Neck | 0.25% | 100.0% | 0.3% | 99.7% |
| E | Total Lung* | 0.01% | 99.8% | 0.1% | 98.0% |
| F | Cranio-spinal* | 1.02% | 95.7% | 1.3% | 96.6% |
| G | Total Skin | -0.72% | 99.8% | N/A | N/A |
| H | Total Body* | 0.41% | 100.0% | 0.9% | 99.3% |
| I | Cranio-spinal* | -0.84% | 95.1% | -0.9% | 95.9% |
| J | Total Body* | -0.81% | 99.9% | 0.7% | 95.0% |
*Due to the large target size, the Delta4 results are the composite of multiple phantom deliveries