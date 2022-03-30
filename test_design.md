## Architecture

<img src="https://user-images.githubusercontent.com/462430/154645917-e3402934-8121-4b55-ab90-4eb11ddece05.png" width="70%">

* Security/Performance/Usability are not currently considered.
* ls command has no state, so no need to consider it

## Test Case Design（abstract）

### Functional::Spec Confirmance::Basic Behavior

Verify the basic behavior as a command, as described in the following document.

https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html#ls-invocation

For example:
* Later options override earlier options that are incompatible.
* by default ls lists the contents of directories, not recursively, and omitting files with names beginning with ‘.’
* By default, the output is sorted alphabetically, according to the locale settings in effect."