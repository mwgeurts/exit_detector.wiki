The proposed tool was designed around two commonly available methods for exporting data from the TomoTherapy system: patient archives and DICOM transit dose export.  The patient archive contains information about the treatment plan, including the optimized fluence, machine agnostic, and machine specific delivery plans.  Use of each of these delivery plan types is described below.  

The DICOM transit dose export feature is new in version 5.0 and enables the user to export the exit-detector response for calibration or patient procedures from the Operator or Planning Station in a DICOM RT Image format.  This approach offers several advantages: the DICOM object is easy to read into third party applications including MATLAB, the data is compressed by projection and therefore a reasonable size, no custom connection is required to the DAS server, and the data can be exported anytime after the treatment is completed (even after the next treatment has been initialized).

Based on these inputs, a workflow was defined using as few steps as possible.  The workflow is illustrated in Figure 1.  After a treatment plan is reviewed by the physician, it is approved and the patient archived.  Following archival, a DQA plan is created using the standard technique.  It is typical at our clinic to develop DQA plans using the Delta4<sup>®</sup> PT diode array phantom (ScandiDos Incorporated, Uppsala, Sweden); however, for this tool it does not matter how a DQA plan is developed.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_process.png)
<b>Figure 1. Exit-detector IMRT QA workflow</b>

Next, the TQA™ Daily QA procedure and a Static Couch DQA of the patient’s DQA plan is delivered on the treatment machine with the couch out of the bore.  One design goal of the proposed tool was to leverage Accuray Incorporated’s TQA Daily QA procedure for determination of all calibration parameters used by the analysis algorithm.  Because this procedure is already run daily as part of morning warm-up, this tool does not require any additional procedures to be delivered to “fine tune” the algorithm.

Finally, the last step involves exporting the Daily QA and Static Couch DQA exit detector data using the DICOM transit dose export feature and running the tool.  A generic DICOM receiver, ImageJ (http://imagej.nih.gov/ij/) was set up to act as a DICOM destination for the TomoTherapy systems and automatically store the incoming exit-detector files in a directory accessible by the tool.  Similarly, the patient archive was also configured to save the archive in a remote directory also accessible by the tool.

## Exit Detector Fluence Computation 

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

## Planned Fluence Retrieval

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

## Fluence Difference Calculation 

The final steps in calculating the fluence difference <i>E</i> for each leaf event is to deliver, DICOM export, and read in the Static Couch exit detector data.  Using the exit detector channel to MLC leaf map determined from the Daily QA run (Figure 4), the measured response R can be extracted.  The planned fluence <i>F</i>, de-convolution (bracketed term in the final equation above) of the measured response <i>R</i>, and difference <i>E</i> are illustrated in sinogram form (a 2D array of leaf vs. projection) for an example head and neck case in Figure 6. 

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_fluencecomparison.png)
<b>Figure 6. Planned (top) and de-convolved measured fluence (middle) relative to a leaf fully open, and fluence difference (bottom)</b>

## Dose Calculation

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

## Gamma Calculation 

Following dose calculation, the last step in analysis is to compare the reference and adjusted dose images using a gamma index.  The tool is capable of using user-provided difference and distance to agreement criteria, but defaults to 3%/3 mm.  Furthermore, the tool defaults to using a <i>global</i> gamma index, where the difference criterion is relative to the maximum dose.  An option exists to compute a <i>local</i> gamma index, where the difference criterion is relative to the reference dose at each voxel it is computed.  There is also a default threshold parameter of 20% (of the maximum dose), below which gamma is not computed or included in histogram computation.

To compute gamma, the reference image is linearly interpolated to a resolution three times the distance to agreement criterion.  Along each axis (x,y,z), the gamma index is computed for each reference dose voxel by searching for the minimum gamma value within twice the distance to agreement criterion within the interpolated reference image.  Constraining the search significantly improves computation time, but restricts the maximum realistic gamma value to 2. 

Gamma computation is based on the formalism presented by D. A. Low et. al., [A technique for the quantitative evaluation of dose distributions.](http://www.ncbi.nlm.nih.gov/pubmed/9608475), Med Phys. 1998 May; 25(5): 656-61 <sup>[24]</sup>.  In this formalism, the Gamma quality index *&gamma;* is defined as follows for each point in measured dose/response volume *Rm* given the reference dose/response volume *Rc*:

*&gamma; = min{&Gamma;(Rm,Rc}&forall;{Rc}*

where:

*&Gamma; = &radic; (r^2(Rm,Rc)/&Delta;dM^2 + &delta;^2(Rm,Rc)/&Delta;DM^2)*,

*r(Rm,Rc) = | Rc - Rm |*,

*&delta;(Rm,Rc) = Dc(Rc) - Dm(Rm)*,

*Dc(Rc)* and *Dm(Rm)* represent the reference and measured doses at each *Rc* and *Rm*, respectively, and

*&Delta;dM* and *&Delta;DM* represent the absolute and Distance To Agreement Gamma criterion (by default 3%/3mm), respectively.  

Figure 7 illustrates the adjusted dose, dose difference (from reference), and 3%/3mm global gamma index for an example head and neck plan on a transverse slice through the PTV at the base of tongue.  The maximum and minimum dose differences and gamma values are listed in the figure, and where within 2.0% and 0.6, respectively.  A full evaluation of results is presented under the Results section.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_gamma.png)
<b>Figure 7. Adjusted dose (left), dose difference (middle), and 3%/3mm gamma index (right) for an example head and neck case</b>

## Dynamic Jaw Compensation

Starting in version 5.0, the TomoTherapy Treatment System is capable of delivering treatments using dynamic jaws<sup>[25-27]</sup>.  The current implementation allows the jaws to move asymmetrically, which is problematic for exit dose detection as the beam will not always be incident on the exit detector. This is illustrated in Figure 8, where the initial and final projections show a marked reduction in deconvolved measured exit detector signal as the front and back jaws close.

![](https://github.com/mwgeurts/exit_detector/blob/master/wiki/Transit_dynamicjaw.png)
<b>Figure 8. Planned vs. deconvolved measured exit detector fluence (left) and jaw profiles (right) for an example dynamic jaw total skin case.

To address this issue, a model is used to determine the exit detector signal loss versus field width given the daily QA and static couch QA data.  Using a quadratic fit, the measured response in regions of changing field width are adjusted to compensate for the signal loss.  Note, using field width rather than front or back jaw position assumes that the loss in signal is similar between jaws, or stated differently, that the exit detector is centered on the beam longitudinally.  It was decided that this approach is more beneficial as it doubles the data points available for generating the model.

## Validation 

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