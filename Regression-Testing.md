The principal features of the Exit Detector Analysis tool have been tested between versions for a set of test cases to determine if regressions have been introduced which may effect the results.  These results are summarized below, grouped by test case.  Note that pre-releases have not been included in this regression testing.

## Head and Neck Test Results

| Test Case | Value |
|-----------|-------|
| Daily QA File | ~/Test_Data/Daily_QA_2.dcm |
| Daily QA Delivery/Series UID | 1.2.826.0.1.3680043.2.200.542995562.839.95757.2832 |
| Patient XML | ~/Test_Data/Patient_0001/0001_patient.xml |
| Static Couch QA UID |  |
| Plan UID |  |
| Fluence UID |  |
| Machine Agnostic UID |  |

| Test | Version 1.0.2 | Version 1.1.0 |
|------|---------------|---------------|
| Daily QA File Loads Successfully | Yes | Yes |
| Leaf Map Identical | Yes | Yes |
| Unshifted Channel Calibration Identical | Yes | Yes |
| Shifted Channel Calibration Identical |   | Yes |
| LSF Identical | Yes | Yes |
| Background Identical | Yes | Yes |
| Daily QA Load Time | 0.198 sec | 0.847 sec<sup>1</sup> |
| Patient Plan Loads Successfully | Yes | Yes |
| Patient Plan Load Time |  |  |
| Static couch QA DICOM Data Loads Successfully | Yes | Yes |
| Auto-Selection Chooses Identical Delivery Plan | Yes | Yes |
| Auto-Selection Time |  |  |
| De-convolved Exit Detector Data Identical |  |  |
| Sinogram Difference Array Identical |  |  |
| Sinogram Difference Statistics Identical |  |  |
| Sinogram Difference Plots Identical |  |  |
| Sinogram Difference Calculation Time |   |   |
| Dynamic Jaw Compensation Identical |  | Yes |
| Remote Computation Server Execution Successful |  |  |
| Remote Computation Server Execution Time |  |  |
| Local Computation Execution Successful |  |  |
| Dose Calculation Image Identical |  | <sup>2</sup> |
| Dose Difference Image Identical |  |  |
| Structures Load Successfully |  | Yes |
| Structure Load Time |  |  |
| Structure Visualization Identical |  | Yes |
| Structure Volumes Identical |  | Yes |
| Structure DVHs Identical |  | Yes |
| Structure DVH Computation Time |  |  |
| Structure Dx/Vx Values Identical |  | Yes |
| Structure Dx/Vx Computation Time |  |  |
| Gamma Computation Successful |  |  |
| Gamma Computation Time |  |  |
| Gamma Index Array Identical |  |  |
| Gamma Statistics Identical |  |  |
| Gamma Histogram Identical |  |  |
| Report Prints Successfully |  |  |
| Report Print Time |  |  |

<sup>1</sup>Timing performed with channel calibration auto-shift enabled

<sup>2</sup>To achieve exactly identical dose calculation, super sampling and azimuthal angles were set back to dose calculator defaults. When modified, only small (<1% local) dose differences were observed for the range of cases tested.

## Regression Test Procedures

The following test procedures describe how the above regression results were acquired.

#### Daily QA Test Procedure

1. Version <= 1.0.2: set breakpoint after `handles = ParseFileQA(handles);`. Version >= 1.1.0: set breakpoint after `handles.dailyqa = LoadDailyQA(...);`
2. Version >= 1.1.0: set `handles.shiftGold = 0;`
3. Version <= 1.0.2: add tic/toc statements immediately before/after `handles = ParseFileQA(handles);`
4. Execute Exit Detector Analysis Application
5. Version <= 1.0.2 only: select DICOM or Archive mode as needed
6. Select Browse next to Daily QA
7. Navigate to daily QA .dcm or .xml and click OK
8. At breakpoint, record and compare background, leaf map, leaf spread, and channel calibration return variables (Version >= 1.1.0, background can also be found in Event log)
9. Version >= 1.1.0: set `handles.shiftGold = 1;` and repeat above steps. Record shift correlation values from Event log
10. Version <= 1.0.2: record tic/toc result. Version >= 1.1.0: record timing statement from Event log

#### DICOM RT Record Load Test Procedure



#### Auto-Select Delivery Plan Test Procedure

1. Version <= 1.0.2: . Version >= 1.1.0: set breakpoint following `[handles.planUID, ~, handles.maxcorr] = MatchDeliveryPlan(...)`
2. Version >= 1.1.0: uncomment `handles.planUID = 'UNKNOWN';` DEBUG statement following `[handles.planUID, handles.rawData] = LoadStaticCouchQA(...)`
4. Execute Exit Detector Analysis Application
5. Version <= 1.0.2 only: select DICOM or Archive mode as needed
6. Select Browse next to Daily QA
7. Navigate to daily QA .dcm or .xml and click OK
8. Select Browse next to 

#### Projection Auto-Alignment Test Procedure


#### Calculate Measured/Difference Sinogram Test Procedure


#### Dynamic Jaw Compensation Test Procedure


#### Dose Calculation Test Procedure


#### Structure/DVH Calculation Test Procedure


#### Gamma Calculation Test Procedure


#### Print Report Test Procedure