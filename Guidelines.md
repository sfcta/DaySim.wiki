1. Run the estimation process using existing specification in DaySim (from a different region implementation). Refer to the [[Estimation Steps|Estimation Steps]].

2. Compare the newly estimated coefficients with existing coefficients:
* If a variable is significant in both existing and new specification
  - Confirm that magnitude and sign are comparable
  - If sign is the same but magnitude is significantly different, investigate further?
  - If the sign itself is different/opposite? If the new sign is not intuitive, drop the variable from specification?
* If a variable is significant in existing but not in new specification
  - Retain it only if it intuitively makes a lot of sense?

3. Drop all the variables found to be very insignificant (> 10% confidence?), update specification, and re-estimate. Iterate through steps 2 and 3 until all estimated coefficients are intuitive and significant.

4. Remove any constraints on coefficients in the existing specification and re-estimate to check if they are significant and that the sign is intuitive.

5. Modify variables in the existing specification that turned out to be insignificant in the new estimation and re-introduce into specification. For example, if the age>35 variable was significant in existing specification but insignificant in the new estimation, try modifying it to age>25, age>45, etc. Similarly, one could make modifications to income and other demographics variables.

6. Explore additional/new variables/interactions to introduce in the specification that would make sense for the current region.


