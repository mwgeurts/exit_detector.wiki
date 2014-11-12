The principal features of the Exit Detector Analysis tool have been tested between versions for a set of test cases to determine if regressions have been introduced which may effect the results.  These results are summarized below, grouped by test case.  Note that pre-releases have not been included in this regression testing.

## 0001 Head and Neck Test Results

* Daily QA File: ~/Test_Data/Daily_QA_2.dcm
* Daily QA Delivery/Series UID: 1.2.826.0.1.3680043.2.200.542995562.839.95757.2832
* Patient XML: ~/Test_Data/Patient_0001/0001_patient.xml
* Static Couch QA UID: 
* Plan UID:
* Fluence UID:
* Machine Agnostic UID:

| Test | Version 1.0.2 | Version 1.1.0 |
|------|---------------|---------------|
| Daily QA File Loads Successfully | Yes | Yes |
| Leaf Map Identical | Yes | Yes |
| Channel Calibration Identical | Yes | Yes<sup>1</sup> |
| LSF Identical | Yes | Yes |
| Background Identical | Yes | Yes |
| Daily QA Load Time |   |  |

<sup>1</sup>With `handles.shiftGold = 0;` set in `ExitDetector()`

## Regression Test Procedures

### Daily QA Test Procedure


### Auto-Select Delivery Plan Test Procedure


### Projection Auto-Alignment Test Procedure


### Calculate Sonogram Difference Test Procedure


### Dynamic Jaw Compensation Test Procedure


### Dose Calculation Test Procedure


### DVH Calculation Test Procedure


## Gamma Calculation Test Procedure

