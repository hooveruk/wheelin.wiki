# Logic

The logic is simple. 

## Fetch the schedule
On the frontend admin selects a date, any date and requests a schedule for that date.
The system dig out the 2 week period based on that date and return schedule data related to that period. Each period is 2 weeks, and each period starts with an odd week number in a year.
## Select a shift
On success data is populated into the table and admin can click on each of 20 rows (each shift has a separate row) and while on that row, click on the Draw shift button.
## Draw shift or clear one
Draw shift will can API to get available employees for the date and shift selected. Behind the scene server is checking which out of 10 employees are available based on the constraints imposed and current schedule status. Returned employees then start spinning until one is selected. Selection is then reported to the server using the API call to schedule a single employee.

Admin can draw any shift on any date, the only constraint is that all shifts on for all dates must be selected before the period starts so that every employee know the rota in advance. But also because of random justice function.

Admin can also clear a shift for any date and employee and draw again. API call to unschedule an employee is called in the back.


## Random justice

Having to draw random items out of a list with set constrains about how the items relate to each other and how many times can they be selected in one round of selection can lead to unwanted consequence. Depending on your luck you could find yourself in a situation where getting to select an item gets harder and harder and in the end impossible because the rules imposed deny selection of any candidate. Get available employee would return nothing. But since we know that in ideal situation all constraints are achievable, I introduced the random Justice. 

randomJustice is a method that will be called in case of an empty employee list, the good justice will again try to be fair and, using random principle, will try to select any of already scheduled shifts, release one that CAN fit the rules for the current spot admin is working on and do the wheel of fortune with that one employee. In case of true randomness randomJustice could be modified to release TWO already scheduled employees. 

This of course leaves us with an empty schedule spot that needs to be filled and selected again. Ideally the last employee available will fit the spot and we will need to draw only once.

## Server side

Auto Draw option will start the server side logic. No fancy wheel and clicking sound, but still the same functionality. Internally the wrapper method will call the same logic sequentially going through days and shifts. To meet the final requirement/constraint that all employees are equally used it will loop the logic as many times as it is needed to be fulfilled (to give the good Justice do its random rulings).
