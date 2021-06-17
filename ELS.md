# Adaptive Exterior Light System

Safety and comfort functions in modern cars are often realized in software running on several electronic control units (ECUs) that connect actuators and sensors. Besides the complexity of such distributed system, such systems must additionally be configurable for different markets or customer preferences.

The described _Adaptive Exterior Light System_ (ELS) integrates essential functions such as the headlights and the turn signals, but also comfort functions such as cornering lights. It receives information both from the user interface (switches, pitman arms, setting menu, etc) and a series of sensors (key position, brightness sensor, steering wheel, etc) and activates the lighting actuators. Different configuration may enable different functions altogether or modify their behaviour.

This page presents the resources relevant for the modelling and subsequent validation and verification of the proposed ELS in Electrum, developed as an answer to the ABZ 2020 [call](https://abz2020.uni-ulm.de/case-study) for case study contributions, mainly based on the reference [document v1.17](https://abz2020.uni-ulm.de/resources/files/casestudyABZ2020v1.17.pdf) and the validation [sequences v1.8](https://abz2020.uni-ulm.de/resources/files/ValidationSequences_v1.8.xlsx).

## Model for the ELS

The Electrum models for the ELS are presented in detail in the ABZ'20 [paper](http://haslab.github.io/TRUST/papers/abz20b.pdf). To handle the multiple variants of ELS, several approaches where explored, resulting in different models:
* Distinct Electrum model for each variant (there are only 4 effectively distinct variants): 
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

where `seq.csv` represents a validation sequence in CSV as described in the [paper](http://haslab.github.io/TRUST/papers/abz20b.pdf), which essentially adds header information to the provided [spreadsheet](https://abz2020.uni-ulm.de/resources/files/ValidationSequences_v1.8.xlsx) format from the case study call. The values of the CSV file are converted into the provided Electrum model and tested for validity. To inspect the actually generated Electrum formula for the provided sequence, pass the option `--pred` to the validator. 

If cells are left empty in the CSV their values will be free in the Electrum encoding and solved during analysis. This allows domain experts to define sequences of input signals, let Electrum find acceptable values for the output signals, and then validate the results. To see the solutions back into CSV, including the assignments to empty cells, pass the option `--csv` to the validator.

Below are the 9 reference validation sequences in the accepted CSV format: 

  * [Validation sequence 1](ELS/sequence1.csv)
  * [Validation sequence 2](ELS/sequence2.csv)
  * [Validation sequence 3](ELS/sequence3.csv)
  * [Validation sequence 4](ELS/sequence4.csv)
  * [Validation sequence 5](ELS/sequence5.csv)
  * [Validation sequence 6](ELS/sequence6.csv)
  * [Validation sequence 7](ELS/sequence7.csv)
  * [Validation sequence 8](ELS/sequence8.csv)
  * [Validation sequence 9](ELS/sequence9.csv)

Sequence 7 has been fixed for what are, in our perspective, inconsistencies with the requirements. Sequence 9 has been adapted due to the lack of arithmetic support of our approach. The Electrum encoding for the sequences has also been integrated in the models provided above for validation within the Analyzer.

Some of these sequences, but with only the input signals defined, are also available to demonstrate the generation of exepected outputs:

  * [Input sequence 1](ELS/isequence1.csv)
  * [Input sequence 2](ELS/isequence2.csv)
  * [Input sequence 3](ELS/isequence3.csv)

Validation sequences can also be animated and inspected in the visualiser of the Electrum Analyzer. Below is the result of these scenarios, under the theme shared above.

### Scenario 1 - Normal light, no daytime light, no ambient light, day 

![S1_0](ELS/images/s1_0.png)
---
![S1_1](ELS/images/s1_1.png)
---
![S1_2](ELS/images/s1_2.png)
---
![S1_3](ELS/images/s1_3.png)
---
![S1_4](ELS/images/s1_4.png)
---
![S1_5](ELS/images/s1_5.png)
---
![S1_6](ELS/images/s1_6.png)
---
![S1_7](ELS/images/s1_7.png)
---
![S1_8](ELS/images/s1_8.png)
---
![S1_9](ELS/images/s1_9.png)
---
![S1_10](ELS/images/s1_10.png)
---
![S1_11](ELS/images/s1_11.png)
---
![S1_12](ELS/images/s1_12.png)
---
![S1_13](ELS/images/s1_13.png)
---
![S1_14](ELS/images/s1_14.png)
---
![S1_15](ELS/images/s1_15.png)
---
![S1_16](ELS/images/s1_16.png)
---
![S1_17](ELS/images/s1_17.png)

### Scenario 2 - Normal light, no daytime light, ambient light, night

### Scenario 3 - Normal light, daytime light, no ambient light, day

### Scenario 4 - Normal light, daytime light, ambient light, night

### Scenario 5 - Normal light, no daytime light, ambient light, night

### Scenario 6 - Turn indicator, no daytime light

### Scenario 7 - Turn indicator and Hazard light, daytime light

### Scenario 8 - Manual high beam

### Scenario 9 - Adaptive high beam, no cruise control  

![S9_0](ELS/images/s9_0.png)
---
![S9_1](ELS/images/s9_1.png)
---
![S9_2](ELS/images/s9_2.png)
---
![S9_3](ELS/images/s9_3.png)
---
![S9_4](ELS/images/s9_4.png)
---
![S9_5](ELS/images/s9_5.png)
---
![S9_6](ELS/images/s9_6.png)
---
![S9_7](ELS/images/s9_7.png)
---
![S9_8](ELS/images/s9_8.png)
---
![S9_9](ELS/images/s9_9.png)
---
![S9_10](ELS/images/s9_10.png)
---
![S9_11](ELS/images/s9_11.png)
---
![S9_12](ELS/images/s9_12.png)
---
![S9_13](ELS/images/s9_13.png)
---
![S9_14](ELS/images/s9_14.png)
---
![S9_15](ELS/images/s9_15.png)
---
![S9_16](ELS/images/s9_16.png)
