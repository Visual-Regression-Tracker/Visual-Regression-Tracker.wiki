Since [release 4.9.0](https://github.com/Visual-Regression-Tracker/Visual-Regression-Tracker/releases/tag/4.9.0) we introduce auto approve feature

## Algorithm 
When feature is enabled and after image comparison test run status is not `ok` we gonna try to auto-approve based on history.

Steps
1. Find test runs that are `approved`, have the same unique attributes and (if exists) baseline image 
1. For already approved test runs find their current baselines 
1. Compare image agains baseline for already approved test

Auto approve test run in case it matches - set test run status `autoApprove`.