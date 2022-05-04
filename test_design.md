## Architecture

<img src="https://user-images.githubusercontent.com/462430/154645917-e3402934-8121-4b55-ab90-4eb11ddece05.png" width="70%">

* Security/Performance/Usability are not currently considered.
* ls command has no state, so no need to consider it

## Test Case Design（abstract）

### Functional::Spec Confirmance::Basic Behavior

Verify the basic behavior as a command, as described in the following document.

https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html#ls-invocation

The test design by CFD according to the above document is as follows:

![Cause-flow-diagram_FunctionalSpec ConfirmanceBasic Behavior](https://user-images.githubusercontent.com/462430/166615637-afa6c737-f996-4931-8e4b-93b149a32de2.png)