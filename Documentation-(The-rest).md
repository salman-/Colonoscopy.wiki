[**Emission Matrix**](https://github.com/salman-/Colonoscopy/tree/master/Code/EmissionMatrix)

Emission matrix or Information matrix is the probability of observing state "a_b_c" given the real state is "d_e_f".

To obtain the emission matrix we need to have colonoscopy sensitivity which for now we consider 0.75 sensitivity of finding small polyps, 0.85 for medium and 0.95 for large polyps. It automatically finds the biggest state (= the state with biggest sum of small, medium, and large polyps) and based on that calculates the emission matrix.

* input: History matrix of patients with more than one colonoscopy
* output: Emission matrix 

****
[**Patient History Sate == History Matrix**](https://github.com/salman-/Colonoscopy/tree/master/Code/Patient_History_State)

Creates two files:
1. The history matrix (= colonoscopy sequence)
2. History matrix for patients with more than 1 colonoscopy

* Input: Aggregated Cleaned_DT
* Output: History matrix, and History matrix for patients with more than 1 colnosocpy


