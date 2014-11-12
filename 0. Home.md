## Summary

This tool was developed to analyze static couch delivery of helical tomotherapy treatment plans and perform dose reconstruction to compare to the optimized patient dose.  The implementation and validation of the tool are presented.  Validation was performed by comparing the dose reconstruction results to ion chamber and IMRT quality assurance phantom measurements for original and intentionally modified treatment plans.  The comparison shows that the methods are accurate in predicting MLC delivery errors. Such a tool allows for comprehensive analysis of the MLC performance on a patient specific basis and its clinical significance, particularly for large field plans where conventional IMRT quality assurance methods are difficult and inconclusive.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_ui.png)

## Introduction

Intensity Modulated Radiation Therapy (IMRT) patient-specific Quality Assurance (QA) is an important component of any IMRT program<sup>[1]</sup>, including helical tomotherapy<sup>[2]</sup>.  Methods to perform IMRT patient-specific QA for helical tomotherapy, also referred to as Delivery Quality Assurance (DQA), commonly include film, ion chamber, and single planar/multi-planar/cylindrical ion chamber or diode arrays<sup>[3-6]</sup>. While these systems provide efficient delivery and analysis and a high degree of confidence in results, with gamma pass rates exceeding 90% using a global 3% dose difference and 3 mm Distance To Agreement (DTA) criterion<sup>[2]</sup>, a major limitation with these systems is their finite size.  Due to its unique delivery, helical tomotherapy is often tasked with treating long or otherwise large fields, such as for craniospinal<sup>[7-11]</sup>, total body/marrow/lymphatic<sup>[12-14]</sup>, or total skin<sup>[15-17]</sup> irradiation.  When performing IMRT QA, the phantom must be re-positioned multiple times to measure each area of the treatment field, or multiple films must be used with a custom large phantom<sup>[18]</sup>.

Use of the exit-detector for helical tomotherapy treatment delivery evaluation has been proposed by a number of authors.  Many focus on its use for in-vivo measurements; the method proposed by Kapatoes et al.<sup>[19]</sup> has been the most thoroughly investigated.   Others, including Chen et al.<sup>[20]</sup> and Sevillano et al.<sup>[21]</sup>, show how the raw exit-detector data can be used to investigate Multi-Leaf Collimator (MLC) performance during patient treatments.  Siebert et al.<sup>[22]</sup> describes how the use of sophisticated auto-associative kernel regression is feasible. 

Concepts from a several of these papers were combined with the focus of using the exit-detector response for supplementing existing pre-treatment IMRT QA methods to generate tool that was simple, efficient, used existing commercially available features and technology without modification to a TomoTherapy<sup>®</sup> HDA Treatment System (Accuray Incorporated, Sunnyvale, CA), emphasized the clinical impact of delivery errors, and could be applied to evaluate the entire treatment regardless of field of view or target length.   The tool has been developed in MATLAB (MathWorks Incorporated, Natick, MA) under the GNU GPLv3 open source license (http://www.gnu.org/licenses/gpl-3.0.html) and is available for download from https://github.com/mwgeurts/exit_detector. 

## Methods 

The proposed tool was designed around two commonly available methods for exporting data from the TomoTherapy system: patient archives and DICOM transit dose export.  The patient archive contains information about the treatment plan, including the optimized fluence, machine agnostic, and machine specific delivery plans.  Use of each of these delivery plan types is described below.  

The DICOM transit dose export feature is new in version 5.0 and enables the user to export the exit-detector response for calibration or patient procedures from the Operator or Planning Station in a DICOM RT Image format.  This approach offers several advantages: the DICOM object is easy to read into third party applications including MATLAB, the data is compressed by projection and therefore a reasonable size, no custom connection is required to the DAS server, and the data can be exported anytime after the treatment is completed (even after the next treatment has been initialized).

Based on these inputs, a workflow was defined using as few steps as possible.  The workflow is illustrated in Figure 1.  After a treatment plan is reviewed by the physician, it is approved and the patient archived.  Following archival, a DQA plan is created using the standard technique.  It is typical at our clinic to develop DQA plans using the Delta4<sup>®</sup> PT diode array phantom (ScandiDos Incorporated, Uppsala, Sweden); however, for this tool it does not matter how a DQA plan is developed.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_process.png)
<b>Figure 1. Exit-detector IMRT QA workflow</b>

Next, the TQA™ Daily QA procedure and a Static Couch DQA of the patient’s DQA plan is delivered on the treatment machine with the couch out of the bore.  One design goal of the proposed tool was to leverage Accuray Incorporated’s TQA Daily QA procedure for determination of all calibration parameters used by the analysis algorithm.  Because this procedure is already run daily as part of morning warm-up, this tool does not require any additional procedures to be delivered to “fine tune” the algorithm.

Finally, the last step involves exporting the Daily QA and Static Couch DQA exit detector data using the DICOM transit dose export feature and running the tool.  A generic DICOM receiver, ImageJ (http://imagej.nih.gov/ij/) was set up to act as a DICOM destination for the TomoTherapy systems and automatically store the incoming exit-detector files in a directory accessible by the tool.  Similarly, the patient archive was also configured to save the archive in a remote directory also accessible by the tool.

### Exit Detector Fluence Computation 

Leveraging concepts previously investigated by other authors, a simple hypothesis was defined, whereas the exit-detector response *R(leaf)* for a given MLC leaf is comprised of a convolution of two components, namely the expected fluence (decomposed into the expected fluence *F(leaf)* plus a delivery error *E(leaf)* multiplied by an exit-detector sensitivity *S(leaf)* calibration factor) and a leaf spread function *LSF*, plus a background signal *B*, as shown in the following equation:

*R = S (F + E) &otimes; LSF + B*

Because *LSF* is assumed to be independent of MLC leaf, the convolution can be reduced to the multiplication of discrete Fourier Transforms according to the convolution theorem, as shown in the following equation:

*FT(R - B) = FT(S(F + E)) &bull; FT(LSF)*

The above equation can therefore be solved for the leaf fluence error *E*, as shown in the equation below:

*E = IFT(FT(R - B) / FT(LSF)) / S - F*

The parameters *S*, *B*, and *LSF* are extracted from the TQA Daily QA module. As shown in Figure 2, the Daily QA procedure uses a dynamic MLC procedure.  Up through projection 2399, all MLC leaves are open and the jaws are open to (-2.4 cm, +2.4 cm), also referred to as J48.   By extracting the exit detector channel response between projections 1000-2000 and dividing by the expected fluence distribution for the same field size, the channel sensitivity can be determined.  An example is shown in Figure 3, where the expected fluence is derived from the TomoTherapy TP+1 dynamic jaw gold standard beam model.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_dailyqa.png)
<b>Figure 2. TQA Daily QA module exit detector response</b>

Next, between projections 5400-5699 only the odd MLC leaves are open, and between projections 5700-5999 only even leaves are open.  This data can be used to define a map of MLC leaf to the exit detector channel that yields the maximum signal.  Figure 4 shows the superimposed even and odd leaf profiles superimposed and the resulting leaf to channel map.  Because the Daily QA procedure includes gantry rotation, this mapping can also be determined as a function of gantry position.  However, for simplicity only the mean channel is used in the proposed algorithm.  Once a leaf channel map is determined, the signal for each leaf can be extracted from the exit-detector response R.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_sensitivity.png)
<b>Figure 3. Comparison of expected and measured exit detector response (left) and the resulting channel sensitivity (right)</b>

From projection 6000 through 6599, banks of eight leaves are sequentially opened with different amounts of modulation.  All other leaves remain closed.  Using the edge of each open leaf bank, the LSF can be determined by measuring the detector response for an open leaf relative to nearby closed leaves.  The result is shown in Figure 5, where the response for ten adjacent closed leaves have has been measured.  The LSF is considered to be symmetric; therefore prior to calculating the discrete Fourier Transform, the LSF is mirrored and zero-padded to 64 leaves such that it is the same length as the number of MLC leaves in the measured exit-detector response R.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_leafmap.png)
<b>Figure 4. Even/odd leaf detector response by channel (left) and map of exit-detector channel to MLC leaf (right)</b>

Finally, the background signal B can be measured using the same projections from the Daily QA response as used for LSF determination by measuring the exit detector signal under the closed leaves further away (i.e., greater than ten leaves) from an open leaf.  The background signal is comprised of electronics leakage (dark current), radiation leakage through the MLC leaves, and scatter from other parts of the TomoTherapy system.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_lsf.png)
<b>Figure 5. Example Leaf Spread Function (left) and discrete Fourier Transform (right)</b>

### Planned Fluence Retrieval

Once the TQA Daily QA module exit-detector data has been parsed, the next step is to extract the expected fluence F for the patient plan from the patient archive.  The patient archive uses eXtensible Markup Language (XML) to reference all treatment plan data and associated binaries.  For each approved treatment plan, there are several variations of the MLC delivery pattern.  Of these, three are worth discussion: the planned fluence, the machine agnostic, and the machine specific delivery plans.  

The planned fluence represents the absolute fluence through each MLC leaf as determined during plan optimization.  These fluence values can be considered “ideal” values, as they do not consider the effects of fractionation of the prescribed dose, including leaf fluence output factors, leaf latency, and thresholding.  These effects are well described by Balog et al.<sup>[3]</sup> and Lissner et al.<sup>[23]</sup>.  The planned fluence delivery plan is used for dose re-calculation, as discussed below.

The machine agnostic and specific delivery plans are created when the optimized treatment plan is fractionated and approved for delivery on the destination treatment system.  As its name suggests, the machine agnostic delivery plan represents the “ideal” fluence after the effects of fractionation, but before MLC-specific corrections are applied, such as leaf latency.  The machine specific delivery plan, alternatively, is the set of delivery instructions for a TomoTherapy treatment system, which when delivered, would deliver the expected fluence contained in the machine agnostic plan.  Therefore, for purposes of this analysis the machine agnostic delivery plan is extracted.

The XPath Java™ API library (javax.xml.xpath) is leveraged to read the patient XML into MATLAB.  The XPath expression <i>//fullDeliveryPlanDataArray/fullDeliveryPlanDataArray</i> is used to identify all delivery plans; subsequently, Table 1 lists the XPath sub-expressions and parameters extracted for each delivery plan.  

<b>Table 1. Values retrieved from the patient XML for determination of the planned fluence</b>

| XPath Expression | Description |
|------------------|-------------|
| <i>deliveryPlan/purpose</i> |	Delivery plan purpose (fluence, machine specific/agnostic) |
| <i>deliveryPlan/dbInfo/databaseParent</i> |	Delivery plan parent Unique Identifier (UID) |
| <i>deliveryPlan/dbInfo/creationTimestamp/date</i> |	Creation Date |
| <i>deliveryPlan/dbInfo/creationTimestamp/time</i> |	Creation Time |
| <i>deliveryPlan/scale</i> |	Plan scale |
| <i>deliveryPlan/totalTau</i> |	Number of leaf events |
| <i>deliveryPlan/states/states/lowerLeafIndex</i> |	Leaf number of the first leaf in the delivery plan binary array |
| <i>deliveryPlan/states/states/numberOfProjections</i> |	Number of projections in binary array |
| <i>deliveryPlan/states/states/numberOfLeaves</i> |	Number of leaves in binary array |
| <i>deliveryPlan/states/states/synchronizeActions/ synchronizeActions/jawVelocity/</i> |	List of front and back jaw velocity changes during plan |
| <i>binaryFileNameArray/binaryFileNameArray</i> |	File name of binary array containing leaf events |

Using the above parameters, the binary file of leaf events can be read and converted into a 2D array of relative leaf open times for each MLC leaf and plan projection (<i>F</i>).  The binary file stores each projection as a pair of leaf events; the first event is the time (in tau units, where one tau equals one projection) when the leaf opens, and the second is the time when the leaf closes.  Subtracting these two values yields the fraction of a projection that the leaf is planned to be open, while the magnitude of the values (rounded down to an integer) is the projection that the event occurs in. 

### Fluence Difference Calculation 

The final steps in calculating the fluence difference <i>E</i> for each leaf event is to deliver, DICOM export, and read in the Static Couch exit detector data.  Using the exit detector channel to MLC leaf map determined from the Daily QA run (Figure 4), the measured response R can be extracted.  The planned fluence <i>F</i>, de-convolution (bracketed term in the final equation above) of the measured response <i>R</i>, and difference <i>E</i> are illustrated in sinogram form (a 2D array of leaf vs. projection) for an example head and neck case in Figure 6. 

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_fluencecomparison.png)
<b>Figure 6. Planned (top) and de-convolved measured fluence (middle) relative to a leaf fully open, and fluence difference (bottom)</b>

### Dose Calculation

Following the above sinogram analysis, the measured difference in fluence E for each leaf and projection has been estimated.  Naturally, it would be advantageous to determine what dosimetric impact these errors have on treatment delivery to the patient.  In the context of adaptive radiotherapy, this difference map could be applied to recalculate dose using the registered daily MVCT.  In the context of IMRT quality assurance, the difference is applied to the planned dose calculation, and the original planned dose is compared to the <i>adjusted</i> plan dose.

Dose re-calculation is performed using the TomoTherapy version 5.0 standalone dose calculator, provided with a research treatment planning workstation through a collaboration agreement with Accuray Incorporated.  The standalone dose calculator accepts a series of input files listed in Table 2.

<b>Table 2. Files required for execution of the standalone dose calculator</b>

| Input File |	Description |
|------------|--------------|
| <i>dcom.header</i> |	Text file containing beam model information specific to the commissioned TomoTherapy Treatment System.  Additional binary files (below) are referenced by this file. |
| <i>cone.img</i> |	Binary file containing the transverse profile.  Also used to determine the expected open field fluence (Figure 3). |
| <i>penumbra.im</i> |	Binary file containing the longitudinal/jaw profiles for various field sizes. |
| <i>lft.img</i> |	Binary file containing the MLC leaf penumbra profiles. |
| <i>fat.img</i> |	Binary file containing the Collapsed Cone Fluence Attenuation Table. |
| <i>kernel.img</i> |	Binary file containing the Collapsed Cone Convolution kernel. |
| <i>ct.header</i> |	Text file containing information about the size, location, and dimensions of the CT image, as well as the CT to density table. |
| <i>ct_0.img</i> |	Binary file containing the CT image. |
| <i>plan.header</i> |	Text file containing information about the treatment plan, including all synchronized and unsynchronized events (jaw velocities, gantry velocity, start angle, starting jaw positions, etc.), as well as the number of MLC leaf events stored in the plan.img binary file. |
| <i>plan.img</i> |	Binary file containing the timing of each MLC leaf open and close event during plan delivery. |
| <i>dose.cfg</i> |	Text file containing information about the size, location, and dimensions of the resulting dose calculation image. |

The beam model information can be extracted from the machine archive, and because it is not patient specific, can be passed directly to the dose calculator without modification by MATLAB.  

The CT files (<i>ct.header</i> and <i>ct_0.img</i>) are generated by searching the patient XML using the XPath expression <i>//fullPlanDataArray/fullPlanDataArray</i> to load all delivery plans in the patient XML, then <i>plan/briefPlan/approvedPlanTrialUID</i> to find which approved plan is associated with the selected machine agnostic delivery plan (using the plan trial UID), then searching for the associated KVCT image using the expression <i>fullImageDataArray/fullImageDataArray/image</i>.  Under this node, Table 3 lists the XPath expressions used to extract the necessary CT specifications.  

<b>Table 3. Values retrieved from the patient XML for determination of the planning CT</b>

| XPath Expression | Description |
|------------------|-------------|
| <i>imageType</i> |	Type of fullImageData.  Should be KVCT. |
| <i>arrayHeader/binaryFileName</i> |	File name of binary data containing the CT image. |
| <i>arrayHeader/dimensions</i> |	Dimensions (x,y,z) of the CT image. |
| <i>arrayHeader/start</i> |	Starting coordinate (x,y,z) of the first voxel. |
| <i>arrayHeader/elementSize</i> |	Size (x,y,z) of each voxel. |

Next, the expression <i>plan/fullDoseIVDT</i> is used to determine the CT to density table associated with the fluence delivery plan identified above. A copy of the imaging equipment archives are stored within each patient archive; by searching through the imaging equipment XML files, the CT to density table referenced by <i>plan/fullDoseIVDT</i> can be determined, and the table extracted.  This data, along with the CT data, is then written to the text file <i>ct.header</i>.  The binary file of the CT image is written to <i>ct_0.img</i>.  The same dimensions, coordinates, and voxel sizes are used to define the <i>dose.cfg</i> text file, such that dose is calculated for each CT voxel (also referred to as <i>Fine</i> calculation).

The <i>plan.header</i> file is generated by searching the patient XML for all treatment delivery parameters of the fluence delivery plan associated with the machine agnostic plan.  This is accomplished by using the XPath expression <i>//fullPlanDataArray/fullPlanDataArray</i> to load all delivery plans in the patient XML, then <i>deliveryPlan/dbInfo/databaseParent</i> to find which fluence delivery plan is associated with the selected machine agnostic delivery plan (using the parent UID).  Table 4 lists the sub-expressions used to extract each delivery parameter required.

<b>Table 4. Values retrieved from the patient XML for determination of the delivery parameters</b>

| XPath Expression | Description |
|------------------|-------------|
| <i>deliveryPlan/purpose</i> |	Delivery plan purpose (fluence, machine specific/agnostic) |
| <i>deliveryPlan/dbInfo/databaseParent</i> |	Delivery plan parent Unique Identifier (UID) |
| <i>deliveryPlan/dbInfo/creationTimestamp/date</i> |	Creation Date |
| <i>deliveryPlan/dbInfo/creationTimestamp/time</i> |	Creation Time |
| <i>deliveryPlan/scale</i> |	Plan scale |
| <i>deliveryPlan/totalTau</i> |	Number of leaf events |
| <i>deliveryPlan/states/states/lowerLeafIndex</i> |	Leaf number of the first leaf in the delivery plan binary array |
| <i>deliveryPlan/states/states/numberOfProjections</i> |	Number of projections in binary array |
| <i>deliveryPlan/states/states/numberOfLeaves</i> |	Number of leaves in binary array |
| <i>deliveryPlan/states/states/unsynchronizeActions/ unsynchronizeActions/gantryPosition</i> |	Starting gantry position/angle |
| <i>deliveryPlan/states/states/unsynchronizeActions/ unsynchronizeActions/jawPosition/</i> |	Front and back starting jaw position |
| <i>deliveryPlan/states/states/unsynchronizeActions/ unsynchronizeActions/isocenterPosition</i> |	Isocenter position (x,y,z) |
| <i>deliveryPlan/states/states/synchronizeActions/ synchronizeActions/gantryVelocity</i> |	Gantry velocity |
| <i>deliveryPlan/states/states/synchronizeActions/ synchronizeActions/jawVelocity/</i> |	List of front and back jaw velocity changes during plan |
| <i>deliveryPlan/states/states/synchronizeActions/ synchronizeActions/isocenterVelocity</i> |	Isocenter velocity/couch speed |
| <i>binaryFileNameArray/binaryFileNameArray</i> |	File name of binary array containing leaf events |

Finally, the leaf event binary file name extracted for the fluence delivery plan can be modified by adjusting the leaf open and close times by the difference map <i>E</i>.  It should be noted that because the compressed exit detector data is being used, the exact timing of each open and close event is unknown.  Therefore, the difference is applied symmetrically, such that the leaf open time is still centered within the projection.  The modified leaf events are saved to <i>plan.img</i>.

To mitigate any potential systematic error between the standalone dose calculator and approved plan, the dose calculation is actually performed twice, first without any changes made to the delivery plan leaf events, and subsequently with the difference map applied.  These doses are referred to as the <i>reference</i> and <i>adjusted</i> doses, respectively.

### Gamma Calculation 

Following dose calculation, the last step in analysis is to compare the reference and adjusted dose images using a gamma index<sup>[24]</sup>.  The tool is capable of using user-provided difference and distance to agreement criteria, but defaults to 3%/3 mm.  Furthermore, the tool defaults to using a <i>global</i> gamma index, where the difference criterion is relative to the maximum dose.  An option exists to compute a <i>local</i> gamma index, where the difference criterion is relative to the reference dose at each voxel it is computed.  There is also a default threshold parameter of 20% (of the maximum dose), below which gamma is not computed or included in histogram computation.

To compute gamma, the reference image is linearly interpolated to a resolution three times the distance to agreement criterion.  Along each axis (x,y,z), the gamma index is computed for each reference dose voxel by searching for the minimum gamma value within twice the distance to agreement criterion within the interpolated reference image.  Constraining the search significantly improves computation time, but restricts the maximum realistic gamma value to 2. 

Figure 7 illustrates the adjusted dose, dose difference (from reference), and 3%/3mm global gamma index for an example head and neck plan on a transverse slice through the PTV at the base of tongue.  The maximum and minimum dose differences and gamma values are listed in the figure, and where within 2.0% and 0.6, respectively.  A full evaluation of results is presented under the Results section.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_gamma.png)
<b>Figure 7. Adjusted dose (left), dose difference (middle), and 3%/3mm gamma index (right) for an example head and neck case</b>

### Validation 

To evaluate the accuracy of this tool, several tests were designed to compare the results of the tool in three areas: ability to measure intentional sinogram differences, absolute dose similarity to ion chamber measurements, and similarity in gamma analysis metrics to existing IMRT QA systems.

For the first test, the TomoPhant commissioning treatment plans 1, 3, and 5 were modified by a known amount: first leaf 32 was “stuck open” (modified to have a leaf open time of 100% for each projection), leaf 42 was “stuck open”, all leaves were randomly closed by 2%, and finally all leaves were randomly closed by 4%.  The plans are summarized in Table 5.  A Static Couch DQA was then run five times, first with the original optimized delivery plan, then once with each intentional modification.

<b>Table 5. Plan parameters for TomoPhant test cases</b>

| Plan | Jaw Mode | Field Size | Pitch | MF | Couch Travel | Tx Time |
|------|----------|------------|-------|----|--------------|---------|
| Plan_01 |	Fixed |	5.0 cm |	0.287 |	1.643 |	14.0 cm |	135.3 sec |
| Plan_03 |	Fixed |	2.5 cm |	0.287 |	1.724 |	9.0 cm |	187.9 sec |
| Plan_05 |	Fixed |	1.0 cm |	0.400 |	1.502 |	6.1 cm |	293.3 sec |

The exit dose was exported for each run and analyzed by the tool, each time using the un-edited machine agnostic delivery plan as a reference.  The unmodified Static Couch DQA result was used to determine the ability of the tool to measure the original plan, while the measured fluence differences <i>E</i> (relative to the original plan Static Couch DQA plan) were compared to the <i>a priori</i> known modification for each test.   In addition, the dose was computed for the original plan, the original plan with each <i>a priori</i> modification, as well as the <i>a posteriori</i> dose difference as (measured by the tool).  

For the next test, the TomoPhant unmodified Static Couch DQA <i>adjusted</i> doses were compared to ion chamber measurements taken in the TomoTherapy cheese phantom.  Because the original CT used for plan optimization was the same phantom as for measurement, this test is akin to comparing the tool’s dose re-calculation results to <i>in vivo</i> measurements.  The absolute difference between the Static Couch DQA dose at each ion chamber point was extracted and compared to the chamber measurement, corrected for temperature/pressure (<i>P<sub>TP</sub></i>), chamber calibration (<i>N<sub>D,w</sub><sup>Co-60</sup></i>), and electrometer calibration (<i>P<sub>elec</sub></i>).

Finally, several test cases representative of the types of patients commonly treated with helical tomotherapy at the University of Wisconsin were optimized.  A summary of the planning parameters is listed in Table 6.  For each plan other than the Total Skin (G) plan, a DQA plan was developed and conducted on the Delta4 phantom.  The plan was evaluated using standard methods<sup>[4]</sup>, 3%/3 mm global gamma using a 20% threshold for gamma reporting.  Next, a Static Couch DQA was delivered and evaluated using this tool.  The fluence difference, dose difference, and 3%/3 mm global gamma results were compared to the Delta4 results.

<b>Table 6. Plan parameters for patient test cases</b>

| ID | Type | Jaw Mode | Field Size | Pitch | MF | Couch Travel | Tx Time |
|----|------|----------|------------|-------|----|--------------|---------|
| A | Head and Neck |	Fixed |	2.5 cm | 0.430 |3.362 |	15.74 cm | 452.8 sec |
| B | Head and Neck | Fixed | 2.5 cm | 0.215 | 2.506 |13.4 cm | 475.4 sec |
| C | Prostate | Fixed | 2.5 cm | 0.287 | 2.295 | 7.7 cm | 310.5 sec |
| D | Head and Neck | Fixed | 2.5 cm | 0.430 | 3.004 | 18.7 cm | 537.9 sec |
| E | Total Lung | Dynamic | 5.0 cm | 0.430 | 2.205 | 39.1 cm | 378.4 sec |
| F | Cranio-spinal | Dynamic | 5.0 cm | 0.287 | 2.210 | 86.7 cm | 897.4 sec |
| G | Total Skin | Fixed | 5.0 cm | 0.215 | 2.135 | 159.2 cm | 2,346.4 sec |
| H | Total Body | Fixed | 5.0 cm | 0.215 | 2.385 | 127.5 cm | 2,362.0 sec |
| I | Cranio-spinal | Dynamic | 2.5 cm | 0.430 | 1.650 | 62.5 cm | 809.8 sec |
| J | Total Body | Fixed | 5.0 cm | 0.430 | 2.358 | 134.7 cm | 1489.4 sec |

## Results 

Table 7 summarizes the comparison between the planned fluence and exit detector-based de-convolved measured fluence for each TomoPhant plan modification.  In the first column, the unmodified plan exit detector fluence was compared to the machine agnostic planned fluence from the patient archive.  The mean and standard deviation difference across all open leaves/projections is reported.  In each remaining column, the modified exit detector result was compared to the machine agnostic fluence with the same modification applied (leaf 32/42 open, 2/4% random reduction in leaf open times) as during plan delivery.

<b>Table 7. Difference between modified planned fluence and de-convolved measured fluence (mean ± standard deviation)</b>

| Plan | Unmodified | Leaf 32 Open | Leaf 42 Open | Random -2%  | Random -4% |
|------|------------|--------------|--------------|-------------|------------|
| Plan_01 | 0.27% ± 1.11% | -0.09% ± 1.03% | 0.03% ± 1.64% | 0.56% ± 2.48% | -0.83% ± 2.67% |
| Plan_03 | -0.28% ± 1.33%  | 0.10% ± 1.69% | 0.37% ± 2.17% | -0.69 ± 3.34% | -0.86% ± 2.82% |
| Plan_05 | -0.62% ± 1.96% | -0.53% ± 1.45% | -0.40% ± 2.74% | -0.62% ± 2.64% | -1.17% ± 2.42% |

In addition, a graphical comparison for the leaf 42 open test plan is provided in Figure 8.  

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_leaf42openfluence.png)
<b>Figure 8. TomoPhant Plan_01 unmodified fluence (top), modified fluence with leaf 42 open (middle), and Static Couch QA de-convolved measured fluence (bottom)</b>

Next, Table 8 summarizes the comparison between the a priori planned dose and a posteriori adjusted dose computed by the tool.  In the first column, the unmodified plan exit detected-based adjusted dose is compared to the original planned dose.  In each remaining column, the modified exit detector-based adjusted dose is compared to the original planned dose re-calculated given the known plan modification. 

<b>Table 8. 3%/3mm global gamma pass rate between modified planned dose and adjusted dose</b>

| Plan | Unmodified | Leaf 32 Open | Leaf 42 Open | Random -2%  | Random -4% |
|------|------------|--------------|--------------|-------------|------------|
| Plan_01 | 100.0% | 99.1% | 99.1% | 98.9% | 97.3% |
| Plan_03 | 100.0% | 98.7% | 97.2% | 98.1% | 96.6% |
| Plan_05 | 100.0% | 99.2% | 98.6% | 97.6% | 96.8% |

An example of the transverse planar doses through the target for the Plan_01 leaf 42 open test, and associated gamma index, is shown in Figure 9.  If the tool could perfectly predict the intentional modification, these dose volumes would be identical.  The gamma pass rate for all voxels greater than 20% of the maximum dose is reported for each comparison, using a global 3%/3mm criterion. 

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_leaf42opendose.png)
<b>Figure 9. A priori planned dose with leaf 42 open (left), a posteriori adjusted dose (middle), and 3%/3mm gamma for Plan_01</b>

Table 9 lists the difference between the adjusted dose reported by the tool and ion chamber measurements for each unmodified TomoPhant plan.  Each column represents a different ion chamber placed at different IEC-x positions along the mid-plane of the phantom.  These ion chamber positions are identical to the standard ion chamber positions used during TomoTherapy Treatment System commissioning.  Positions between -1.5 cm and +10 cm are within the target, while the others are in low dose regions.

<b>Table 9. Difference between adjusted dose and ion chamber measurement at various IEC-x positions along TomoPhantom</b>

| Plan | -10.5cm  Dose | -1.5cm Dose | 2.0cm Dose | 6.0cm Dose | 10.0cm Dose | 12.0cm Dose |
|------|---------------|-------------|------------|------------|-------------|-------------|
| Plan_01 | -1.49% | 1.24% | 1.13% | 0.16% | 0.61% | 1.90% |
| Plan_03 | -1.50% | 1.20% | 1.83% | 1.67% | 0.80% | 1.52% |
| Plan_05 | -0.81% | 0.21% | 1.23% | 1.26% | 1.49% | 0.41% |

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

## Discussion 

In all tests, the tool was able to effortlessly load in the measured data and patient archives and conduct the analysis as shown in Figure 1 in several minutes.  Therefore, the design criterion has been met for making the tool practical for daily clinical use.  Also, in each validation category, different capabilities of the exit detector analysis tool were investigated.  When intentional errors were introduced into the delivery plan, Table 7 and Figure 8 suggest that the analysis is capable of identifying the fluence differences with similar uncertainty to the un-modified plan.  Furthermore, when the exit detector-based measurements were used to reconstruct the planned dose, Table 8 and Figure 9 suggest that the tool can predict the effect each delivery plan modification would have on planned dose.

When investigating the absolute dose reconstruction accuracy of the tool, Table 9 shows how the exit detector-based results reasonably agree with ion chamber measurements.  The differences were normally distributed (p = 0.014) with a 95% confidence interval of (-1.39%; 2.82%).  Normality was evaluated using the Shapiro-Wilk test.  Finally, when compared to existing DQA methods, the tool yielded absolute dose and gamma metrics similar to Delta4-based results.  The absolute dose metric differences from Table 10 were normally distributed (p = 0.007) with a 95% confidence interval of (-1.28%; 0.85%).  Similarly, the gamma pass rate differences were normally distributed (p = 0.011) with a 95% confidence interval of (-2.87%; 4.22%).

## Conclusions 

Exit detector-based dose reconstruction offers powerful advantages for supplementing existing patient specific IMRT quality assurance methods, which specific utility for patient cases that exceed the size of existing quality assurance measurement systems.  The algorithm presented is straightforward and provides accurate, in depth analysis on a leaf-by-leaf basis.  Our initial validation tests show that this method yields reasonable accuracy.

It should be noted that this type of analysis focuses mainly on MLC leaf differences and their effects on patient dose, and that there are numerous other mechanisms for plan delivery failure.  However, given a robust quality management program that tests the remaining components (such as couch velocity, gantry rotation, jaw motion, and output/beam quality), the optimized MLC pattern remains the most variable and patient-specific component of TomoTherapy treatment plan delivery, and this tool offers a direct and comprehensive solution with the opportunity to visualize the clinical significance of MLC delivery errors.

For future work, additional validation tests will be performed with more clinical cases to determine the sensitivity of this tool to identify “failing” IMRT QA plans.  Also, this tool can be easily extended to include Dose Volume Histogram (DVH)-based and other quality metrics, offering the potential to increase the relevance of IMRT QA by providing more clinical insight into the dosimetric impact of the measurement results<sup>[25]</sup>.

## References 

1. Ezzel, G. A.; Galvin, J. M.; Low, D.; Palta, J. R.; Rosen, I.; Sharpe, M. B.; Xia, P.; Xiao, Y.; Xing, L.; Yu, C. X. Guidance document on delivery, treatment planning, and clinical implementation of IMRT: Report of the IMRT subcommittee of the AAPM radiation therapy committee. Med. Phys. 2003, 30 (8), 2089-2115.
2. Langen, K. M.; Papanikolaou, N.; Balog, J.; Crilly, R.; Followill, D.; Goddu, S. M.; Grant III, W.; Olivera, G.; Ramsey, C.; Shi, C. QA for helical tomotherapy: Report of the AAPM Task Group 148. Med. Phys. 2010, 37 (9), 4817-4853.
3. Balog, J.; Olivera, G.; Kapatoes, J. Clinical helical tomotherapy commissioning dosimetry. Med. Phys. 2003, 30 (12), 3097-3106.
4. Geurts, M.; Gonzalez, J.; Serrano-Ojeda, P. Longitudinal study using a diode phantom for helical tomotherapy IMRT QA. Med. Phys. 2009, 36 (11), 4977-4983.
5. VanEsch, A.; Clermont, M.; Devillers, M.; Iori, M. On-line quality assurance of rotational radiotherapy treatment delivery by means of a 2D ion chamber array and the Octavius phantom. Med. Phys. 2007, 34 (10), 3825-3837.
6. Feygelman, V.; Opp, D.; Javedan, K.; Saini, A. J.; Zhang, G. Evaluation of a 3D diode array dosimeter for helical tomotherapy delivery QA. Med Dosim. 2010, 35 (4), 324-329.
7. Peñagarícano, J. A.; Papanikolaou, N.; Yan, Y.; Youssef, E.; Ratanatharathorn, V. Feasibility of cranio-spinal axis radiation with the Hi-Art tomotherapy system. Radiotherapy and Oncology 2005, 76 (1), 72-78.
8. Bauman, G.; Yartsev, S.; Coad, T.; Fisher, B.; Kron, T. Helical tomotherapy for craniospinal radiation. Br. J. Radiol. 2005, 78, 548-552.
9. Sharma, D. S.; Gupta, T.; Jalali, R.; Master, Z.; Phurailatpam, R. D.; Sarin, R. High-precision radiotherapy for craniospinal irradiation: evaluation of three-dimensional conformal radiotherapy, intensity-modulated radiation therapy and helical TomoTherapy. Br. J. Radiol. 2009, 82, 1000-1009.
10. Parker, W.; Brodeur, M.; Roberge, D.; Freeman, C. Standard and Nonstandard Craniospinal Radiotherapy Using Helical TomoTherapy. Int. J. Rad. Onc. Biol. Phys. 2010, 77 (3), 926-931.
11. Mavroidis, P.; Shi, C.; Plataniotis, A.; Delichas, G.; Costa Ferreira, B.; Rodriguez, S.; Lind, B. K.; Papanikolaou, N. Comparison of the helical tomotherapy against the multileaf collimator-based intensity-modulated radiotherapy and 3D conformal radiation modalities in lung cancer radiotherapy. Br. J. Radiol. 2011, 84, 161-172.
12. Hui, S.; Kapatoes, J.; Fowler, J.; Henderson, D.; Olivera, G.; Manon, R. R.; Gerbi, B.; Mackie, T. R.; Welsh, J. S. Feasibility study of helical tomotherapy for total body or total marrow irradiation. Med. Phys. 2005, 32 (10), 3214-3224.
13. Schultheiss, T. E.; Wong, J.; Liu, A.; Olivera, G.; Somlo, G. Image-guided total marrow and total lymphatic irradiation using helical tomotherapy. Int. J. Rad. Onc. Biol. Phys. 2009, 67 (4), 1259-1267.
14. Wong, J.; Rosenthal, J.; Liu, A.; Schultheiss, T.; Forman, S.; Somlo, G. Image-guided total-marrow irradiation using helical tomotherapy in patients with multiple myeloma and acute leukemia undergoing hematopoietic cell transplantation. Int. J. Rad. Onc. Biol. Phys. 2009, 73 (1), 273-279.
15. Sarfehnia, A.; Poon, E.; Davis, S. D.; Fleming, A.; Mitchell, D.; Freeman, C. A novel approach to total skin irradiation using helical TomoTherapy. Prac. Rad. Onc. 2013.
16. Lin, C. T.; Shiau, A. C.; Tien, H. J.; Yeh, H. P.; Shueng, P. W.; Hsieh, C. H. An Attempted Substitute Study of Total Skin Electron Therapy Technique by Using Helical Photon Tomotherapy with Helical Irradiation of the Total Skin Treatment: A Phantom Result. BioMed Research International 2013.
17. Hsieh, C. H.; Schueng, P. W.; Lin, S. C.; Tien, H. J.; Shiau, A. C.; Chou, Y. H.; Wu, M. H.; Wang, J. W.; Chen, C. K.; Chen, Y. J. Helical Irradiation of the Total Skin with Dose Painting to Replace Total Skin Electron Beam Therapy for Therapy-Refractory Cutaneous CD4+ T-Cell Lymphoma. BioMed Research International 2013.
18. Takahashi, Y.; Hui, S. K. Fast, simple, and informative patient-specific dose verification method for intensity modulated total marrow irradiation with helical tomotherapy. Rad. Onc. 2014, 9, 34.
19. Kapatoes, J. M.; Olivera, G. H.; Reckwerdt, P. J.; Fitchard, E. E.; Schloesser, E. A.; Mackie, T. R. Delivery verification in sequential and helical tomotherapy. Phys. Med. Biol. 1999, 44, 1815-1841.
20. Chen, Q.; Westerly, D.; Fang, Z.; Sheng, K.; Chen, Y. TomoTherapy MLC verification using exit detector data. Med. Phys. 2012, 39 (1), 143-152.
21. Sevillano, D.; Mínguez, C.; Sánchez, A.; Sánchez-Reyes, A. Measurement and correction of leaf open times in helical tomotherapy. Med. Phys. 2012, 39 (11), 6972-6980.
22. Seibert, R. M.; Ramsey, C. R.; Garvey, D. R.; Hines, J. W.; Robinson, B. H.; Outten, S. S. Verification of helical tomotherapy delivery using autoassociative kernel regression. Med. Phys. 2007, 34 (8), 3249-3262.
23. Lissner, S.; Schubert, K.; Klüter, S.; Oetzel, D.; Debus, J. A method for testing the performance and the accuracy of the binary MLC used in helical tomotherapy. Z. Med. Phys. 2013, 23, 153-161.
24. Low, D. A.; Harms, W. B.; Mutic, S.; Purdy, J. A. A technique for the quantitative evaluation of dose distributions. Med. Phys. 1998, 25 (5), 656-661.
25. Zhen, H.; Nelms, B. E.; Tomé, W. A. Moving from gamma passing rates to patient DVH-based QA metrics in pretreatment dose QA. Med. Phys. 2011, 38 (10), 5477-5489.