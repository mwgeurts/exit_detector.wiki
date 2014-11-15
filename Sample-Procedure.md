## Summary
The following standard operating procedure documents the method for DQA plan preparation, delivery, analysis, and documentation of TomoTherapy treatments using the Exit Detector Analysis application. Deviations from this procedure should be approved by a staff physicist and documented with the DQA report. Exit detector based IMRT analysis is indicated for TomoTherapy treatments where the treatment length exceeds the Extended Field Acquisition length of the Delta4 phantom, or where the width of the treatment field exceeds the diameter of the Delta4 phantom. In particular, total body and skin irradiation plans should be analyzed according to the procedure below.

## Rationale
The methods used by this protocol have been derived from the following prior work investigating the TomoTherapy exit detector for treatment delivery verification. Validation of this method was presented at the 2014 Accuray Users meeting in Minneapolis, MN.

1. Kapatoes, J. M.; Olivera, G. H.; Reckwerdt, P. J.; Fitchard, E. E.; Schloesser, E. A.; Mackie, T. R. Delivery verification in sequential and helical tomotherapy. Phys. Med. Biol. 1999, 44, 1815-1841.
2. Chen, Q.; Westerly, D.; Fang, Z.; Sheng, K.; Chen, Y. TomoTherapy MLC verification using exit detector data. Med. Phys. 2012, 39 (1), 143-152.
3. Sevillano, D.; Mínguez, C.; Sánchez, A.; Sánchez-Reyes, A. Measurement and correction of leaf open times in helical tomotherapy. Med. Phys. 2012, 39 (11), 6972-6980.
4. Seibert, R. M.; Ramsey, C. R.; Garvey, D. R.; Hines, J. W.; Robinson, B. H.; Outten, S. S. Verification of helical tomotherapy delivery using autoassociative kernel regression. Med. Phys. 2007, 34 (8), 3249-3262.
5. Lissner, S.; Schubert, K.; Klüter, S.; Oetzel, D.; Debus, J. A method for testing the performance and the accuracy of the binary MLC used in helical tomotherapy. Z. Med. Phys. 2013, 23, 153-161.

## DQA Plan Preparation
Because static couch QA plans can only be created from DQA plans, a DQA plan must be created for the approved patient treatment plan before exit detector analysis can be performed. It does not matter how the DQA plan is developed (phantom choice, placement, lasers, etc), so long as no scaling is used. See Delivery Quality Assurance (DQA) for TomoTherapy Plans or the Accuray Delivery QA Guide for instructions on how to create a DQA plan.

## Daily QA Delivery
If a TQA Daily QA procedure has not been delivered already on this day, it should be delivered prior to delivery of the patient plan according to the following instructions.

1. Go to the TomoTherapy Operator Station
2. Open the patient selector and select Plan_01 under the ZZZZZ TQA Daily QA patient
3. Select OK
4. Click on the Calibrate tab and select an available scheduled procedure
   1. If an available procedure is not available, right click on a performed procedure and select Create QA Procedure
5. Click Prepare Calibration
6. Verify that the couch is retracted from the bore, and that no other objects are present in the bore
7. When the Couch Control Panel appears, select Ready
   1. Click Yes to confirm the couch position
8. Follow the instructions on the Operator Station to deliver the daily QA procedure

## Plan Delivery
The DQA plan should be delivered as a Static Couch QA procedure such that the exit detector response can be measured without the couch present.

1. Open the patient selector and select the DQA plan for the intended patient
2. Select OK
3. Click on the Treatment Tab and right click on an available scheduled procedure
4. In the right click menu, select Generate Static Couch QA Procedure
   1. A static couch QA procedure will now appear in the list
5. Select the static couch QA procedure and click Prepare Calibration
6. Verify that the couch is retracted from the bore, and that no other objects are present in the bore
7. When the Couch Control Panel appears, select Ready
   1. Click Yes to confirm the couch position
8. Follow the instructions on the Operator Station to deliver the patient QA procedure

## Archive Patient and Daily QA
The exit detector analysis application can extract exit detector data from patient archives or Transit Dose DICOM files. However, an archive of the approved treatment plan is still required to obtain the delivery plan, CT, structures, and reference dose data for evaluation of any measured discrepancies.

1. On the TomoTherapy Operator Station or Planning Station, click on the Tools menu
2. Select Archive/Retrieve Data, then Patient Data, then Archive Patient Data
3. In the Patient Selection window that appears, select the ZZZZZ TQA Daily QA patient and click OK
4. Wait for the Archive Success message to appear
5. Repeat the above steps to archive the patient
6. Open Windows Explorer and navigate to C:\tomo\exports\patient
7. Copy the ZZZZZ TQA Daily QA and patient archives
   1. Verify that the date and time of the archives are correct
8. Paste the archives to an encrypted USB drive or network drive

## Results Analysis

The measured static couch QA exit detector data should be processed using the Exit Detector Analysis MATLAB application and reviewed by a staff physicist.  Areas in the sinogram should be noted where the planned and measured fluence disagree and what impact, if any, occurs to the planned dose.  Also, typically the gamma pass rate at 3%/3mm will exceed 95%.

1. On a DHO workstation, open MATLAB and execute ExitDetector.m
2. Verify in the event log (stdout panel in MATLAB, or command terminal if executed as a compiled executable) that dose calculation is enabled
  1. If not, verify that the remote computation server is running
3. Next to 1. Select Daily QA File, click Browse
  1. A file selection window will appear
4. In the file type dropdown, select Patient Archive (*.xml)
5. Navigate to the location of the ZZZZZ TQA Daily QA patient archive
6. Select the ZZZZZ TQA Daily QA_patient.xml file and click OK
7. Review the channel calibration, leaf map, and leaf spread function result plots
8. Next to Select Patient Archive, click Browse
  1. A file selection window will appear
9. Navigate to the location of the patient archive
10. Select the PATIENT NAME_patient.xml file and click OK
  1. Wait for the static couch QA and patient plan to load
  2. If the patient archive does not contain any static couch QA files (for example, if the archive was created before the static couch QA was delivered), a window will appear prompting you to select the static couch QA exit detector DICOM file
11. When prompted to Continue to Calculate Dose?, click Yes
  1. Wait for the dose calculation to complete
12. When prompted to Continue to Calculate Gamma?, click Yes
  1. Wait for the gamma calculation to complete
13. Review the results

## Documentation
Following analysis, a report should be generated and stored in the patient's electronic medical record along with any supplementary ion chamber point or diode phantom IMRT QA results.

1. On the Exit Detector Analysis UI, click Print Report
  1. A PDF report will be generated and open in the default PDF viewer application
2. Save the PDF report to the ARIA Echart network directory
3. Open ARIA, and import the PDF to the patient documents using the document type P-IMRT QA.