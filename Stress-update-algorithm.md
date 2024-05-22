# Update stress first
One option of updating stress is to do it after the first velocity map step.
This tends to cause energy accumulation over time - however it is fast.

# Update stress last
By updating the stress after moving the MPs (at the end of the step) USL schemes tend to dissipate energy.


# Modified-Update stress last
MUSL does a second round of momentum mapping at the end of the step and uses the newly mapped velocities to calculate stress - MUSL schemes tend to perform better than USL but are expensive due to the double mapping.