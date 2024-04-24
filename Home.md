# Welcome to the Agile-software project management wiki!

## Code review/definition of done
The code is reviewed with at least 2 other people who did not work on it. The code should work and fit the acceptance criteria we have

## Merging
Before merging, it is recommended to merge the target branch into the branch you are pushing to. This helps avoid indirectly causing issues in other systems. This practice ensures that any changes in the target branch are integrated and tested with your updates, reducing the likelihood of conflicts or errors when the branches are finally merged. It acts as a precautionary step, allowing you to address any discrepancies or compatibility issues in advance. This proactive approach helps maintain system stability.

## Code style
Everyone in our project uses the same code style. Specifically, we are using common C# and Unity conventions to make sure that the code is readable and easy to maintain. We also utilize programming principles to maintain good code quality. One concrete example is that we title our test methods using the following format: “WhatIsTested_GivenInput_ExpectedResult()”.

## Branch naming
We name our branches after our issues. Like this User-Story-X-Title, similar to our issues. So we can easily check what branch is connected to what issue.
