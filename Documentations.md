# **Data cleaner**

**Data sets Format**

We received data sets with different formats. Our code (cleaning step) works based on the very first cleaning data set we received. This means we use the "combined" sheet of the datasets we received. We have Ann Arbor and Detroit in this format. But for other datasets received (Indianapolis till now) we have to convert the format manually to the format we are working with.

![Folder structure](https://user-images.githubusercontent.com/47282968/82953299-2094d600-9f70-11ea-9dd4-c3213a918fa5.png)

**Data set Folder structure**

* Original DT: contains original DT with compatible format with our code 
* Final DT: == Merged DT, each row in this file is elusively for one patient combination of polyps of small, medium and large size are considered with their exact location and being distal/proximal
* Capsules: breaks each patient 6 capsules to 6 rows
* Emission Matrix: information matrix, example probability of observing state "2_2_2" given the state is "3_2_2"
* Final state transition matrix: How many times we had transition from state 0_0_0 to  1_1_1. It looks at the patients with more than one colonoscopy and then counts how many times a patient went from state x to y and finally sums these numbers for all patients. 



[**Polyp size cleaner** ](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/PolypSizeCleaner.py)


cleaning the data set we consider the following criteria 
* We consider the [0-5] millimetre polyps as small
* we consider [6,9] millimetre polyps as medium
* we consider [10, inf) as large polyps 

Hint: [a,b] "a" and "b" are included 

when the polyp size includes two different sizes, for example 
* 8-12 mm
* 1-6 mm
* 2-22 mm
then we take average of the size and we consider the average as the size 
example: 
1-6 mm polyp has average of 3.5 mm witch is considered as small.



[**Quantification of number of polyps**](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/QuantificationOfNumberOfSessiles.py)


Originally we received data sets with a column named "Number of Sessile" witch includes words such as 
* few
* multiple
* many
* etc

![Quantification ](https://user-images.githubusercontent.com/47282968/82978688-c6fdcd00-9faa-11ea-9c18-53045259a6e5.png)

This part of the code handles all such wordings and converts them to numbers. 
The latest version of data-sets we received this issue is solved but there is another observation as 3+ which is replacement of all those wordings. In current version of our code, we count the 3,4,5,... observed in that column and get the distribution and then we replace the 3+ based on these probabilities

   


## **Polyp Frequency**
**Polyp-size frequency** 
To count the polyp-size frequency, (how many times each polyp_size has been observed) we don't consider the state 0_0_0 (manually done, there is no code for removing 0_0_0 state, but the other steps there is code).

Example: 
if we want to know how many times we had 0 small polyp, we only consider patients that at least had one medium or large polyp. The same thing is considered for medium and large

**polyp frequency**
To count how many times each polyp is observed, we consider the state 0_0_0 and all other states. For example to know out of all the people who undergo colonoscopy how many times the patient had no polyp we consider all the states. 

**State Frequency**
We consider the largest state (which has the largest number of polyps) and based on that we count how many times each state is observed.




