[**Emission Matrix**](https://github.com/salman-/Colonoscopy/tree/master/Code/EmissionMatrix)

Emission matrix or Information matrix is the probability of observing state "a_b_c" given the real state is "d_e_f".

To obtain the emission matrix we need to have colonoscopy sensitivity which for now we consider 0.75 sensitivity of finding small polyps, 0.85 for medium and 0.95 for large polyps. It automatically finds the biggest state (= the state with biggest sum of small, medium, and large polyps) and based on that calculates the emission matrix.

* input: History matrix of patients with more than one colonoscopy
* output: Emission matrix 

****
[**Patient History Sate == History Matrix**](https://github.com/salman-/Colonoscopy/tree/master/Code/Patient_History_State)

In history matrix we don't care about the year in which the colonoscopy is conducted, and we consider the first colonoscopy for each patient as _time0_ then we go to _time1_ which means next time step (6 month or more) if the patient had gone under colonoscopy we would fill out the _time1_ colonoscopy result if not we leave the cell empty 

Example:
patient 1 had colonoscopy in years 2010,2012,2015, so his history matrix would be as follows:

![History Matrix](https://user-images.githubusercontent.com/47282968/83055710-d5370200-a019-11ea-8075-c8b0872c91ae.png)

Creates two files:
1. The history matrix (= colonoscopy sequence)
2. History matrix for patients with more than 1 colonoscopy

* Input: Aggregated Cleaned_DT
* Output: History matrix, and History matrix for patients with more than 1 colnosocpy

****


[**Natural Polyp Grwth**](https://github.com/salman-/Colonoscopy/tree/master/Code/PolypNaturalGrowth)

In natural polyp growth we get two files as input:
* Input 1: state sequence simulated (real state)
* Input 2: History matrix for patients with more than 1 colonoscopy (observed states)

The ou




