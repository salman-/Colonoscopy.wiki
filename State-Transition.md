We would like to track the state of paitent during the time. We define the status of paitent by `number of small polyps`,`number of medium polyps` and `number of large polyps`. The states starts from `0_0_0` and finishes in `6_6_6`. 

### [Code link](https://github.com/salman-/Colonoscopy/blob/master/Code/StateTransition/ObtainStateTransitions.py)

The code creates a square matrix which has states in `rows` and `columns`. Each cells of the matrix shows the number of states changes from a given state (`FromState`) to the other state (called `ToState`).

The output of this functionality is saved `State Transition/ DataSet / 1`. The output can be saved either in `.csv` or `.json` format.