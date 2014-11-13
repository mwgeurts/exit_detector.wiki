The principal features of the Exit Detector Analysis tool have been tested between versions for a set of test cases to determine if regressions have been introduced which may effect the results.  These results are summarized below, grouped by test case.  Note that pre-releases have not been included in this regression testing.  Computation times are presented based on the following system configuration.

| Specification | Local Workstation | Remote Workstation |
|---------------|-------------------|--------------------|
| Operating System |  |  |
| Processor | | |
| Memory | | |
| Graphics Card | | |
| Additional Software | MATLAB R2014b | gpusazdose 5.0.0 |

## Head and Neck Test Results

| Input Data | Value |
|-----------|-------|
| Daily QA File | ~/Test_Data/Daily_QA_2.dcm |
| Daily QA Delivery/Series UID | 1.2.826.0.1.3680043.2.200.542995562.839.95757.2832 |
| Patient XML | ~/Test_Data/Patient_0001/0001_patient.xml |
| Transit Dose DICOM File | ~/Test_Data/Static_Couch_QA_0001.dcm |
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
| Patient Plan Load Time | 0.452 sec | 0.544 sec |
| Static couch QA DICOM Data Loads Successfully | Yes | Yes |
| Auto-Selection Chooses Identical Delivery Plan | Yes | Yes |
| Auto-Selection Time | 0.755 sec | 1.057 sec |
| De-convolved Exit Detector Data Identical | Yes | Yes |
| Sinogram Difference Array Identical | Yes | Yes |
| Sinogram Difference Statistics Identical | Yes<sup>2</sup> | Yes |
| Sinogram Difference Plots Identical | Yes | Yes |
| Deconvolution/Difference Calculation Time | 0.031 sec | 0.038 sec |
| Dynamic Jaw Compensation Identical |  | Yes |
| Remote Computation Server Execution Successful | Yes | Yes |
| Remote Computation Server Execution Time | 122 sec | 48.0 sec |
| Local Computation Execution Successful |  | Yes |
| Dose Calculation Image Identical | Yes | Yes<sup>3</sup> |
| Dose Difference Image Identical | Yes | Yes |
| Structures Load Successfully |  | Yes |
| Structure Load Time |  | 4.61 sec |
| Structure Visualization Identical |  | Yes |
| Structure Volumes Identical |  | Yes |
| Structure DVHs Identical |  | Yes |
| Structure DVH Computation Time |  | 9.86 sec |
| Structure Dx/Vx Values Identical |  | Yes |
| Structure Dx/Vx Computation Time |  | 0.178 sec |
| Gamma Computation Successful | Yes | Yes |
| Gamma Computation Time | 58.4 sec<sup>4</sup> | 53.1 sec |
| Gamma Index Array Identical | Yes | Yes<sup>5</sup> |
| Gamma Statistics Identical | Yes | Yes<sup>5</sup> |
| Gamma Histogram Identical | Yes | Yes<sup>5</sup> |
| Report Prints Successfully |  | Yes |
| Report Print Time |  | 3.78 sec |

<sup>1</sup>Timing performed with channel calibration auto-shift enabled

<sup>2</sup>Issue #12 Mean LOT bug was fixed in Version 1.1.0 and later, resulting in corrected LOT and LOT Error calculations

<sup>3</sup>To achieve exactly identical dose calculation to Version 1.0.2 and earlier, super sampling and azimuthal angles were set back to dose calculator defaults, and the reference dose was calculated as well. When modified, only small (<1% local) dose differences were observed for the range of cases tested.  In all comparisons from Version 1.1.0 on, the results (and timing) are compared using the default values.

<sup>4</sup>Gamma index computation was computed with Parallel Computing enabled and 3 worker processes.

<sup>5</sup>To achieve exactly identical gamma index calculation to Version 1.0.2 and earlier, restrict search was enabled and the resolution was reduced from 20 (default) to 5.  In all comparisons from Version 1.1.0 on, the results (and timing) are compared using the default values.

## Regression Test Procedures

The following test procedures document how the above regression results were acquired.  Notes are provided where different versions require different steps.

#### Daily QA Test Procedure

1. Version <= 1.0.2: set breakpoint after `handles = ParseFileQA(handles);`. Version >= 1.1.0: set breakpoint after `handles.dailyqa = LoadDailyQA(...);`
2. Version >= 1.1.0: set `handles.shiftGold = 0;`
3. Version <= 1.0.2: add tic/toc statements immediately before/after `handles = ParseFileQA(handles);`
4. Execute Exit Detector Analysis Application
5. Version <= 1.0.2 only: select DICOM or Archive mode as needed
6. Select Browse next to Select Daily QA
7. Navigate to daily QA .dcm or .xml and click OK
8. At breakpoint, record and compare background, leaf map, leaf spread, and channel calibration return variables (Version >= 1.1.0, background can also be found in Event log)
9. Version >= 1.1.0: set `handles.shiftGold = 1;` and repeat above steps. Record shift correlation values from Event log
10. Version <= 1.0.2: record tic/toc result. Version >= 1.1.0: record timing statement from Event log

#### Plan Load Test Procedure

1. Version <= 1.0.2: add tic/toc statements immediately before/after `handles = ParseFileXML(handles);`
2. Execute Exit Detector Analysis Application
3. Version <= 1.0.2 only: select DICOM or Archive mode as needed
4. Select Browse next to Select Daily QA
5. Navigate to daily QA .dcm or .xml and click OK
6. Version <= 1.0.2 DICOM mode only: Select Exit Dose RT Record
7. Select Browse next to Select Patient Archive
8. Navigate to patient archive .xml and click OK
9. If multiple static couch QA delivery plans exist, select the appropriate one
10. Version >= 1.1.0: when prompted to Calculate Dose, select No.
11. Verify that the plan loads without error
12. Version <= 1.0.2: record the tic/toc result. Version >= 1.1.0: record plan load timing statement from Event log

#### DICOM RT Record Load Test Procedure

1. Version >= 1.1.0: add `returnDQAData = cell(0);` line immediately above `if size(returnDQAData,2) == 0` line in `LoadStaticCouchQA()`
2. Version <= 1.0.2: set breakpoint following `handles = ParseFileDQA(handles);` in `MainPanel()`. Version >= 1.1.0: set breakpoint following `Event(['Static Couch QA successfully parsed from ', name]);` in `LoadStaticCouchQA()`
3. Execute Exit Detector Analysis Application
4. Version <= 1.0.2 only: select DICOM mode
5. Select Browse next to Select Daily QA
6. Navigate to daily QA .dcm or .xml and click OK
7. Version <= 1.0.2: Select Exit Dose RT Record, then navigate to the static couch .dcm and click OK. Version >= 1.1.0: when prompted, navigate to the static couch .dcm and click 
8. At breakpoint, review the rawData and exitInfo variables

#### Auto-Select Delivery Plan Test Procedure

1. Version <= 1.0.2: add tic/toc statements immediately before/after `handles = AutoSelectDeliveryPlan(handles);`. Version >= 1.1.0: uncomment `handles.planUID = 'UNKNOWN';` DEBUG statement following `[handles.planUID, handles.rawData] = LoadStaticCouchQA(...)`
2. Version <= 1.0.2: set breakpoint following `handles = AutoSelectDeliveryPlan(handles);` toc statement. Version >= 1.1.0: set breakpoint following `[handles.planUID, ~, handles.maxcorr] = MatchDeliveryPlan(...)` in `ExitDetector()`
3. Execute Exit Detector Analysis Application
4. Version <= 1.0.2 only: select DICOM or Archive mode as needed
5. Select Browse next to Select Daily QA
6. Navigate to daily QA .dcm or .xml and click OK
7. Version <= 1.0.2 DICOM mode only: Select Exit Dose RT Record, then navigate to the static couch .dcm and click OK
8. Select Browse next to Select Patient Archive
9. Navigate to patient archive .xml and click OK
10. If multiple static couch QA delivery plans exist, select the appropriate one
11. At breakpoint, compare sinogram and planUID auto selection variables
12. Version <= 1.0.2: record the tic/toc result. Version >= 1.1.0: record match delivery plan timing statement from Event log

#### Projection Auto-Alignment Test Procedure


#### Calculate Deconvolved/Difference Sinogram Test Procedure

1. Version <= 1.0.2: add tic/toc statements immediately before/after `handles = UpdateSinogramResults(handles);`.
2. Version >= 1.1.0: set `handles.shiftGold = 0;` in `ExitDetector()`
3. Execute Exit Detector Analysis Application
4. Version <= 1.0.2 only: select DICOM or Archive mode as needed
5. Version >= 1.1.0 only: uncheck Dynamic Jaw Compensation
6. Select Browse next to Select Daily QA
7. Navigate to daily QA .dcm or .xml and click OK
8. Version <= 1.0.2 DICOM mode only: Select Exit Dose RT Record
9. Select Browse next to Select Patient Archive
10. Navigate to patient archive .xml and click OK
11. If multiple static couch QA delivery plans exist, select the appropriate one
12. Version >= 1.1.0: when prompted to Calculate Dose, select No.
13. Version <= 1.0.2: record the tic/toc result. Version >= 1.1.0: record sinogram difference computation timing statement from Event log
14. Compare sinogram plots and statistics

#### Dynamic Jaw Compensation Test Procedure

1. Version >= 1.1.0 only: repeat <b>Calculate Deconvolved/Difference Sinogram Test Procedure</b> with `handles.shiftGold = 1;` in `ExitDetector()` and Dynamic Jaw Compensation checked

#### Dose Calculation Test Procedure

1. Version <= 1.0.2: add tic/toc statements immediately before/after `handles = CalcDose(handles);`

#### Structure/DVH Calculation Test Procedure


#### Gamma Calculation Test Procedure

1. Version <= 1.0.2: add tic/toc statements immediately before/after `handles = CalcGamma(handles);`

#### Print Report Test Procedure

