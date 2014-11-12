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
| Unshifted Channel Calibration Identical | Yes | Yes |
| Shifted Channel Calibration Identical |   | Yes |
| LSF Identical | Yes | Yes |
| Background Identical | Yes | Yes |
| Daily QA Load Time | 0.198 sec | 0.847 sec |

## Regression Test Procedures

The following test procedures describe how the above regression results were acquired.

#### Daily QA Test Procedure

1. Version <= 1.0.2: set breakpoint after `handles = ParseFileQA(handles);`. Version >= 1.1.0: set breakpoint after `handles.dailyqa = LoadDailyQA(...);`
2. Version >= 1.1.0: set `handles.shiftGold = 0;`
3. Version <= 1.0.2: add tic/toc statements immediately before/after `handles = ParseFileQA(handles);`
4. Execute Exit Detector Analysis Application.
5. Version <= 1.0.2 only: select DICOM or Archive mode as needed.
6. Select Browse
7. Navigate to daily QA .dcm or .xml and click OK
8. At breakpoint, record and compare background, leaf map, leaf spread, and channel calibration return variables (Version >= 1.1.0, background can also be found in Event log).
9. Version >= 1.1.0: set `handles.shiftGold = 1;` and repeat above steps. Record shift correlation values from Event log.
10. Version <= 1.0.2: record tic/toc result. Version >= 1.1.0: record timing statement from Event log.

#### Auto-Select Delivery Plan Test Procedure


#### Projection Auto-Alignment Test Procedure


#### Calculate Sonogram Difference Test Procedure


#### Dynamic Jaw Compensation Test Procedure


#### Dose Calculation Test Procedure


#### DVH Calculation Test Procedure


#### Gamma Calculation Test Procedure
