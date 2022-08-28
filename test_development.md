## Architecture

<img src="https://user-images.githubusercontent.com/462430/187053221-93b75e71-a97d-4ef2-95e5-1a0875a8119b.png" width="60%">

* Security/Performance/Usability are not currently considered.
* ls command has no state(regarding input data), so no need to consider it.
* Test design refers to the gnu specification.

## Test Design

Although there are aspects of the ls command specification that should be tested, such as "What information is listed" and "Sorting the output," for the proof of test design concepts, we will only cover the basic behavior and the typical options of the ls command, such as "Which files are listed".

### Functional_SpecConfirmance_BasicBehavior

Verify the basic behavior as a command, as described in the following document.

https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html#ls-invocation

The test design by CFD according to the above document is as follows(Using GIHOZ):

<img src="https://user-images.githubusercontent.com/462430/185015310-be761d65-b129-4ae1-8db6-46f4edc7ba43.png" width="80%">

#### High Level Test Cases

https://gihoz.com/users/snsk/repositories/ls_testing/documents/cause_flow_diagram/991c7722-3cee-4519-aba7-86b0de69bc93

#### Low Level Test Cases (Implementation）

https://github.com/snsk/ls_testing/blob/main/features/Functional_SpecConfirmance_BasicBehavior.feature
https://github.com/snsk/ls_testing/blob/main/features/steps/Functional_SpecConfirmance_BasicBehavior.py

### Functional_SpecConfirmance_Arguments_Single_WhichFilesAreListed

Verify the single arguments as a command, described in the following document. In this section, we will test the "which files to list" argument alone.

https://www.gnu.org/software/coreutils/manual/html_node/Which-files-are-listed.html

The test design by CFD according to the above document is as follows(Using GIHOZ):
*vi(value independent): Specify appropriate values according to test conditions at the time of test implementation, independent of test design.

![Cause-flow-diagram_Functional_SpecConfirmance_Arguments_Single_WhichFilesAreListed](https://user-images.githubusercontent.com/462430/167243345-f53e4191-2fe1-43d1-8e45-ef756f33bd91.png)

#### High Level Test Cases

https://gihoz.com/users/snsk/repositories/ls_testing/documents/cause_flow_diagram/ffb93c29-1194-4d49-bf7c-aa66abc107d4

#### Low Level Test Cases (Implementation）

https://github.com/snsk/ls_testing/blob/main/features/Functional_SpecConfirmance_Arguments_Single_WhichFilesAreListed.feature
https://github.com/snsk/ls_testing/blob/main/features/steps/Functional_SpecConfirmance_Arguments_Single_WhichFilesAreListed.py

### Functional_SpecConfirmance_Arguments_Combination_WhichFilesAreListed

Two combinations of options were generated with the following code.

```python
arg_combi_list = list(itertools.combinations(args ,2))
```

There is no expected behavior in the Gnu manual for the combination of options. Therefore, Tested the behavior on Ubuntu 20.04 LTS with pytest by setting the expected behavior with an immediate value as a test oracle.

#### Testware

https://github.com/snsk/ls_testing/blob/main/combi_testware.py

### Robustness_File_Hierarchy_Fuzzing

Various directory and file structures will be generated and given to the ls command to verify that no serious malfunctions such as crashes or freezes occur. The following elements of directory and file structures are assumed.

* Number of directories
* Length of directory name
* Directory hierarchy
* Number of files
* Length of file names

General restrictions for Linux and file systems are as follows

* Maximum length of file names (directory names) is 255 bytes
* Maximum length of path names is 1023 bytes

Although not a specific system constraint, it has been reported that the shell crashes if the number of files is too large, and this is not a crash of the ls command, so the maximum number of files to be generated should be limited to about 1000.

### Robustness_Arguments_Fuzzing

Execute a random combination of options for the ls command. The directory structure to be executed is a 1/10th of the structure of Hierarchy Fuzzing. The options to be combined are those supported by Ubuntsu at the time of the test run and selected within the scope of this test as follows.

* __arg_array = ["-a", "-A", "-B", "-d", "-H", "--dereference-command-line-symlink-to-dir", "--sort=size", "--sort=extension","--sort=none", "--hide=*.a","--ignore=*.a", "-L","-R", "."]

### Robustness_Consider_Noise

This test deals with noise that is not covered by the conformance test based on the specification. A ralph chart is used to organize the structure of the test.

<img src="https://user-images.githubusercontent.com/462430/185053926-08dd68bc-2f8a-4bcb-a316-36fa518f9176.png" width="70%">

* The **input** to the ls command is the directory/file structure, command line arguments and the **output** is the data that will be formatted and printed to standard output. These are covered in the conformance testing, hierarchy fuzzing and arguments fuzzing.
* In pure behavior, the ls command does not maintain **state** affected by input data, execution history, etc.
* Therefore, noise is the main consideration here. The expected noise for the ls command is as follows.

#### Noise
* ID1:Has no permission.
* ID2:Not exist file/directory name.

#### Active Noise
* Long long file/directory name(fuzzing covered).
* Long long file path(fuzzing covered).

#### Low Level Test Cases (Implementation）

https://github.com/snsk/ls_testing/blob/main/features/Robustness_Consider_Noise.feature
https://github.com/snsk/ls_testing/blob/main/features/steps/Robustness_Consider_Noise.feature.py