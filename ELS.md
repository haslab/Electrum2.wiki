# Adaptive Exterior Light System

Safety and comfort functions in modern cars are often realized in software running on several electronic control units (ECUs) that connect actuators and sensors. Besides the complexity of such distributed system, such systems must additionally be configurable for different markets or customer preferences.

The described _Adaptive Exterior Light System_ (ELS) for the automotive domain integrates essential functions such as the headlights and the turn signals, but also comfort functions such as cornering lights. It receives information both from the user interface (switches, pitman arms, setting menu, etc) and a series of sensors (key position, brightness sensor, steering wheel, etc) and activates the lighting actuators. Different configuration may enable different functions altogether or modify their behaviour.

This page presents the resources relevant for the modelling and subsequent validation and verification of the proposed ELS in Electrum, developed as an answer to the ABZ 2020 [call](https://abz2020.uni-ulm.de/case-study) for case study contributions, mainly based on the reference [document v1.17](https://abz2020.uni-ulm.de/resources/files/casestudyABZ2020v1.17.pdf) and the validation [sequences v1.8](https://abz2020.uni-ulm.de/resources/files/ValidationSequences_v1.8.xlsx).

## Model for the ELS

The Electrum models for the ELS are presented in detail in the ABZ'20 [paper](http://haslab.github.io/TRUST/papers/abz20b.pdf). To handle the multiple variants of ELS, several approaches where explored, resulting in different models:
* Distinct Electrum model for each variant (there are only 4 effectively distinct variants): 
  * EU [model](ELS/els_EU.ele) (==DriverPosition) 
  * USA [model](ELS/els_USA.ele) (==Canada,==DriverPosition)
  * EU+ArmouredVehicle [model](ELS/els_EU_armored.ele) (==DriverPosition)
  * USA+ArmouredVehicle [model](ELS/els_USA_armored.ele) (==Canada,==DriverPosition) 
* A single [model](ELS/els_multi.ele) in pure Electrum under a variability idiom
* A single "colourful" Electrum [model](ELS/els_color.ele) under an extension for feature annotations.

The following [theme](ELS/els.thm) can be applied to all the above models for improved visualisation in the Electrum Analyzer.

The colourful Electrum was adapted from the following [publication](https://nmacedo.github.io/pubs/SETTA19.pdf) for Alloy, and an experimental version of the Analyzer is available [here](https://haslab.github.io/Electrum/electrum-2.0-colorful-alpha.jar).

_Note:_ While these models were initially developed for Electrum 2.0, they have been updated for Electrum 2.1 in order to be analysable by the latest version of the tool, except for the colorful model since the prototype Analyzer was not updated to Electrum 2.1.


## Validation sequences

A [validator](ELS/els-validator-v0.1.jar) for the reference validation sequences has been developed that converts CSV sequences into Electrum and back. To use it simply run from the command line:

`java -jar els-validator-v0.1.jar els_multi.ele seq.csv`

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

Some of these sequences, but with only the input signals defined, are also available to demonstrate the generation of expected outputs:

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

![S2_0](ELS/images/s2_0.png)
---
![S2_1](ELS/images/s2_1.png)
---
![S2_2](ELS/images/s2_2.png)
---
![S2_3](ELS/images/s2_3.png)
---
![S2_4](ELS/images/s2_4.png)
---
![S2_5](ELS/images/s2_5.png)
---
![S2_6](ELS/images/s2_6.png)
---
![S2_7](ELS/images/s2_7.png)
---
![S2_8](ELS/images/s2_8.png)
---
![S2_9](ELS/images/s2_9.png)
---
![S2_10](ELS/images/s2_10.png)
---
![S2_11](ELS/images/s2_11.png)
---
![S2_12](ELS/images/s2_12.png)

### Scenario 3 - Normal light, daytime light, no ambient light, day

![S3_0](ELS/images/s3_0.png)
---
![S3_1](ELS/images/s3_1.png)
---
![S3_2](ELS/images/s3_2.png)
---
![S3_3](ELS/images/s3_3.png)
---
![S3_4](ELS/images/s3_4.png)
---
![S3_5](ELS/images/s3_5.png)
---
![S3_6](ELS/images/s3_6.png)
---
![S3_7](ELS/images/s3_7.png)
---
![S3_8](ELS/images/s3_8.png)

### Scenario 4 - Normal light, daytime light, ambient light, night

![S4_0](ELS/images/s4_0.png)
---
![S4_1](ELS/images/s4_1.png)
---
![S4_2](ELS/images/s4_2.png)
---
![S4_3](ELS/images/s4_3.png)
---
![S4_4](ELS/images/s4_4.png)
---
![S4_5](ELS/images/s4_5.png)
---
![S4_6](ELS/images/s4_6.png)

### Scenario 5 - Normal light, no daytime light, ambient light, night

![S5_0](ELS/images/s5_0.png)
---
![S5_1](ELS/images/s5_1.png)
---
![S5_2](ELS/images/s5_2.png)
---
![S5_3](ELS/images/s5_3.png)
---
![S5_4](ELS/images/s5_4.png)
---
![S5_5](ELS/images/s5_5.png)
---
![S5_6](ELS/images/s5_6.png)
---
![S5_7](ELS/images/s5_7.png)

### Scenario 6 - Turn indicator, no daytime light

![S6_0](ELS/images/s6_0.png)
---
![S6_1](ELS/images/s6_1.png)
---
![S6_2](ELS/images/s6_2.png)
---
![S6_3](ELS/images/s6_3.png)
---
![S6_4](ELS/images/s6_4.png)
---
![S6_5](ELS/images/s6_5.png)
---
![S6_6](ELS/images/s6_6.png)
---
![S6_7](ELS/images/s6_7.png)
---
![S6_8](ELS/images/s6_8.png)
---
![S6_9](ELS/images/s6_9.png)
---
![S6_10](ELS/images/s6_10.png)
---
![S6_11](ELS/images/s6_11.png)
---
![S6_12](ELS/images/s6_12.png)
---
![S6_13](ELS/images/s6_13.png)
---
![S6_14](ELS/images/s6_14.png)
---
![S6_15](ELS/images/s6_15.png)
---
![S6_16](ELS/images/s6_16.png)
---
![S6_17](ELS/images/s6_17.png)
---
![S6_18](ELS/images/s6_18.png)
---
![S6_19](ELS/images/s6_19.png)
---
![S6_20](ELS/images/s6_20.png)
---
![S6_21](ELS/images/s6_21.png)
---
![S6_22](ELS/images/s6_22.png)
---
![S6_23](ELS/images/s6_23.png)
---
![S6_24](ELS/images/s6_24.png)
---
![S6_25](ELS/images/s6_25.png)
---
![S6_26](ELS/images/s6_26.png)
---
![S6_27](ELS/images/s6_27.png)

### Scenario 7 - Turn indicator and Hazard light, daytime light

![S7_0](ELS/images/s7_0.png)
---
![S7_1](ELS/images/s7_1.png)
---
![S7_2](ELS/images/s7_2.png)
---
![S7_3](ELS/images/s7_3.png)
---
![S7_4](ELS/images/s7_4.png)
---
![S7_5](ELS/images/s7_5.png)
---
![S7_6](ELS/images/s7_6.png)
---
![S7_7](ELS/images/s7_7.png)
---
![S7_8](ELS/images/s7_8.png)
---
![S7_9](ELS/images/s7_9.png)
---
![S7_10](ELS/images/s7_10.png)
---
![S7_11](ELS/images/s7_11.png)
---
![S7_12](ELS/images/s7_12.png)
---
![S7_13](ELS/images/s7_13.png)
---
![S7_14](ELS/images/s7_14.png)
---
![S7_15](ELS/images/s7_15.png)
---
![S7_16](ELS/images/s7_16.png)
---
![S7_17](ELS/images/s7_17.png)
---
![S7_18](ELS/images/s7_18.png)

### Scenario 8 - Manual high beam

![S8_0](ELS/images/s8_0.png)
---
![S8_1](ELS/images/s8_1.png)
---
![S8_2](ELS/images/s8_2.png)
---
![S8_3](ELS/images/s8_3.png)
---
![S8_4](ELS/images/s8_4.png)
---
![S8_5](ELS/images/s8_5.png)
---
![S8_6](ELS/images/s8_6.png)
---
![S8_7](ELS/images/s8_7.png)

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
