1. Run the estimation process using existing specification in DaySim (from a different region implementation). Refer to the [[Estimation Steps|Estimation Steps]]. It is possible that the existing specification might not converge in ALOGIT. If that is the case, a manual process of identifying the "problem" variable needs to be undertaken. This is done by fixing (not estimating) one variable at a time until convergence is achieved.

2. If the above step is successful, remove any constraints on coefficients in the existing specification. For example, few variables might have been fixed in the *.alo file in the existing specification (look for coefficients with "T" in the relevant F12 file). Unconstrain such variable coefficients and re-estimate to check if they are significant and that the sign is intuitive.

3. Compare the newly estimated coefficients with existing coefficients:
- If a variable is significant in both existing and new specification
  - Confirm that magnitude and sign are comparable

  - If sign is the same but magnitude is significantly different? Investigate further. This could imply that units and/or range of the variable in the estimation dataset are significantly different from original dataset (SACOG).

  - If the sign itself is different/opposite? Do not drop the variable yet. Try to understand it in the context of other variables in the model. For instance, a dummy variable might be meaningful only relative to some base. Leave the variable in the specification until just before finalizing the model. If the sign still does not make intuitive sense, check the input dataset and if no issues are found, consider asserting an intuitive coefficient value (this could be based on existing/original specification).

- If a variable is significant in existing but not in new specification
  - Still retain it in the specification. The reasoning behind this is that including an insignificant variable would not affect the estimation results much but excluding a significant variable will end up biasing the other coefficients. It is possible that our dataset does not have enough variation in it to support its significance.

---

The following steps could apply in a subsequent round of estimation. For now, we want to avoid making changes to the model specification code in DaySim trunk. If we do this, we would need to use the region specific customization protocol and submit pull requests to RSG main DaySim trunk and pass tests.

4. Modify variables in the existing specification that turned out to be insignificant in the new estimation and re-introduce into specification. For example, if the age>35 variable was significant in existing specification but insignificant in the new estimation, try modifying it to age>25, age>45, etc. Similarly, one could make modifications to income and other demographics variables.

5. Explore additional/new variables/interactions to introduce in the specification that would make sense for the current region.


