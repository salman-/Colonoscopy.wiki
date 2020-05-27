
[# **Data Cleaner**](https://github.com/salman-/Colonoscopy/tree/master/Code/DataCleaner)

![Data cleaner](https://user-images.githubusercontent.com/47282968/82979712-5d32f280-9fad-11ea-846d-0bf1dc16bfa7.png)

****
[**Data set Folder structure** ](https://github.com/salman-/Colonoscopy/tree/master/Code/datasets)

We received data sets with different formats. 

Our cleaning steps work based on the very first cleaning data-set we received. This means we use the "combined" sheet of the datasets we received. We have Ann Arbor and Detroit in this format. But for other datasets received (Indianapolis till now) we have to convert the format manually to the format we are working with.

![Data sets](https://user-images.githubusercontent.com/47282968/82979805-979c8f80-9fad-11ea-9d3a-325a40fed8a1.png)


* Original DT: contains original DT with compatible format with our code 
* Final DT: == Merged DT, each row in this file is elusively for one patient combination of polyps of small, medium and large size are considered with their exact location and being distal/proximal
* Capsules: breaks each patient 6 capsules to 6 rows
* Emission Matrix: information matrix, example probability of observing state "2_2_2" given the state is "3_2_2"
* Final state transition matrix: How many times we had transition from state 0_0_0 to  1_1_1. It looks at the patients with more than one colonoscopy and then counts how many times a patient went from state x to y and finally sums these numbers for all patients. 
* Polyps: separates data-sets in which each only consists of small, medium, or large polyps over the first cleaning step


****
[**Polyp Extractor**](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/PolypExtractor.py)

This files breaks each patient's capsules. So if a patient has 6 capsules with this part of code there will be 6 rows created each having the information of one capsule. Later information of these rows(capsules) combines and for each patient we will have one specific row. This step is for ease of computation and used in the cleaning process. 
****



[**Reduced state method 1** ](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/ReduceStatesMethod1.py)

This part creates the cleaned-DT which means it gets the merged_DT and gives out the Final_DT. Final_DT is the file with the final state of patients. The result is such that, each row represent a unique colonoscopy and this colonoscopy is represented as a state (small_medium_large). At this aggregation is not done on colonoscopies with less than 6 month.

In addition at this step we consider patients with "Adenocarcinoma" pathology result as patients with cancer. We call cancer state as 9_9_9. 

We also can add a criterion in this step, and patients with more than a certain number of polyps (for example 7) can be considered with a specific state (6_6_6) 

The result of this part is as follow:
![Final cleand_DT](https://user-images.githubusercontent.com/47282968/82981086-b6505580-9fb0-11ea-8015-307bd4a52740.png)

****

[**Restructure Location**](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/RestructureLocation.py)






****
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
1-6 mm polyp has average of 3.5 mm which is considered as small.



[**Quantification of number of polyps**](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/QuantificationOfNumberOfSessiles.py)


Originally we received data sets with a column named "Number of Sessile" which includes words such as 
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




