## Architecture

<img src="https://user-images.githubusercontent.com/462430/154645917-e3402934-8121-4b55-ab90-4eb11ddece05.png" width="70%">

* Security/Performance/Usability are not currently considered.
* ls command has no state, so no need to consider it

## Test Case Design（abstract）

### Functional_SpecConfirmance_BasicBehavior

Verify the basic behavior as a command, as described in the following document.

https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html#ls-invocation

The test design by CFD according to the above document is as follows(Using GIHOZ):

![Cause-flow-diagram_FunctionalSpec ConfirmanceBasic Behavior](https://user-images.githubusercontent.com/462430/166615637-afa6c737-f996-4931-8e4b-93b149a32de2.png)

#### Test Cases

https://gihoz.com/users/snsk/repositories/ls_testing/documents/cause_flow_diagram/991c7722-3cee-4519-aba7-86b0de69bc93

### Functional_SpecConfirmance_Arguments_Single_WhichFilesAreListed

Verify the single arguments as a command, described in the following document. In this section, we will test the "which files to list" argument alone.

https://www.gnu.org/software/coreutils/manual/html_node/Which-files-are-listed.html



