# Welcome to the Initial_sol_Transportation-problem wiki!
## Algorithm for the Northwest Solution technique
### Step 1
Select the northwest corner cell of the tableau. Send the shipment in that cell to the lesser of source availability and destination requirement. If zero, associate that cell with a BV at a zero value.
### Step 2
Decrease by the amount in the cell both the availability and destination requirements (row and column). Delete row or column, whichever has remaining supply or demand equal to zero. In case of a tie (degeneracy) delete either the row or the column, not both.
### Step 3
When all supplies have been exhausted and all demands filled, STOP. Otherwise, Go to Step 1. 
