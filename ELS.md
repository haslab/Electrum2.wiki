# Adaptive Exterior Light System

This page presents the resources relevant for the modelling and subsequent validation and verification of an Automotive Adaptive Exterior Light System (ELS) in Electrum, developed as an answer to the ABZ 2020 [call](https://abz2020.uni-ulm.de/case-study) for case study contributions, mainly based on the reference [document v1.17](https://abz2020.uni-ulm.de/resources/files/casestudyABZ2020v1.17.pdf) and the validation [sequences v1.8](https://abz2020.uni-ulm.de/resources/files/ValidationSequences_v1.8.xlsx).

## Model for the HL3 Concept

The Electrum models for the ELS are presented in detail in the [pre-print](ELS/preprint.pdf) paper. To handle the multiple variants of ELS, several approaches where explored, resulting in different models:
* Distinct model for each variant (effectively there are only 4 distinct variants): 
  * EU [model](ELS/AdaptiveExteriorLight_EU.ele) (==DriverPosition) 
  * USA [model](ELS/AdaptiveExteriorLight_USA.ele) (==Canada,==DriverPosition)
  * EU+ArmouredVehicle [model](ELS/AdaptiveExteriorLight_EU_Armored.ele) (==DriverPosition)
  * USA+ArmouredVehicle [model](ELS/AdaptiveExteriorLight_USA_Armored.ele) (==Canada,==DriverPosition) 
* A single model in pure Electrum [model](ELS/AdaptiveExteriorLight_multi.ele) under a variability idiom
* A single "colourful" Electrum [model](ELS/AdaptiveExteriorLight_color.ele) under an extension for feature annotations.

The following [theme](ELS/AdaptiveExteriorLight.thm) can be applied to all the above models for improved visualisation in the Electrum Analyzer.

The colourful Electrum was adapted from the following [publication](https://nmacedo.github.io/pubs/SETTA19.pdf) for Alloy, and an experimental version of the Analyzer is available [here](ELS/colorful-electrum-alpha.jar).

## Validation sequences

A [validator](ELS/els-validator-v0.1.jar) for the reference validation sequences has been developed that converts CSV sequences into Electrum and back. To use it simply run from the command line:

`java -jar els-validator-v0.1.jar AdaptiveExteriorLight_multi.ele seq.csv`

where `seq.csv` represents a validation sequence in CSV as described in the [pre-print](ELS/preprint.pdf), which essentially adds a header information to the provided [spreadsheet](https://abz2020.uni-ulm.de/resources/files/ValidationSequences_v1.8.xlsx) format from the case study call. The values of the CSV are converted into the provided Electrum model and tested for validity. To see the actually generated Electrum formula for the sequence, pass the option `--pred` to the validator. 

If cells are left empty in the CSV their values will be free in the Electrum encoding and solved during analysis. This is useful to, for instance, define sequences of input signals and let Electrum find possible values for the output signals. To see the resulting CSV, including the assignments to empty cells, pass the option `--csv` to the validator.

Below are the reference validation sequences in the accepted CSV format: 

  * [Validation sequence 1](ELS/sequence1.csv)
  * [Validation sequence 2](ELS/sequence2.csv)
  * [Validation sequence 3](ELS/sequence3.csv)
  * [Validation sequence 4](ELS/sequence4.csv)
  * [Validation sequence 5](ELS/sequence5.csv)
  * [Validation sequence 6](ELS/sequence6.csv)
  * [Validation sequence 7](ELS/sequence7.csv)
  * [Validation sequence 8](ELS/sequence8.csv)
  * [Validation sequence 9](ELS/sequence9.csv)

Sequence 7 has been fixed for what are, in our perspective, inconsistencies. Sequence 9 has been adapted due to the lack of arithmetic support of our approach. The Electrum encoding for the sequences has also been integrated in the models provided above for validation within the Analyzer.

The same sequences but with only the input signals defined are also available for solving:

  * [Input sequence 1](ELS/isequence1.csv)
  * [Input sequence 2](ELS/isequence2.csv)
  * [Input sequence 3](ELS/isequence3.csv)
  * [Input sequence 4](ELS/isequence4.csv)
  * [Input sequence 5](ELS/isequence5.csv)
  * [Input sequence 6](ELS/isequence6.csv)
  * [Input sequence 7](ELS/isequence7.csv)
  * [Input sequence 8](ELS/isequence8.csv)
  * [Input sequence 9](ELS/isequence9.csv)

