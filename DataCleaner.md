# Original Dataset Structure

![](https://user-images.githubusercontent.com/4312244/64904724-360dec80-d6ce-11e9-9479-f7f6153d35c4.png)


***
### [Quantification Of Number Of Sessiles](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/QuantificationOfNumberOfSessiles.py)

Sometimes `the number of Sessiles` is explained with words in the original dataset. We have replaced them with quantitative alternatives. 

 The below table explains the quantitative and qualitative alternatives :



| __Qualtivative value__ | __Quantivative value__ |
|-------------|------------|
| Few | 2   |
|  probable   | 1 |
|  Multiple   | 3 |
|  Several   | 3 |
|  many   | 4 |
 


# Dataset schema

### [Data entities](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/dataSeperator.py)

The `polyp based dataset` can be divided into a few smaller *data entities*. We tried to separate each entity from the others, but at the same time keeping them connected using `primary and Foreign key` concepts in database.

![dataset schema](https://user-images.githubusercontent.com/4312244/72676500-1f1f4280-3a92-11ea-8973-681bc54a2feb.png)


# Polyp based dataset

### [Merging the needed entities ](https://github.com/salman-/Colonoscopy/blob/master/Code/DataCleaner/dataMerger.py)

After breaking each row into different data entity, we `join` some of the needed entities and skip the rest. For instance, we do not need the `Therapy` and `Symptoms`, thus we do not join these two elements. The output of this function is  `Merged.csv` file which is stored in the `DataCleaner/datasets/Final DT`

# Size based structure of Patient Status



![](https://user-images.githubusercontent.com/4312244/72676542-863cf700-3a92-11ea-92aa-d0621f3ff317.png)

# Final structure of dataset

By running the `Main.py` on the `State Transition` it gives the below structure

![](https://user-images.githubusercontent.com/4312244/72677125-3f9ecb00-3a99-11ea-9d08-0a61cd45504b.png)

# The different parts of colon

![](https://user-images.githubusercontent.com/4312244/72676557-a371c580-3a92-11ea-8cc4-0587e61de60f.png)

#### We can categorize the 13 different location of the colon into 2 main categories:

1. **Right**

cecum, ascending colon,ileocecal valve,hepatic flexure,transverse colon,splenic flexure,appendix

2. **Left**

descending colon,sigmoid colon,rectum,rectosigmoid

