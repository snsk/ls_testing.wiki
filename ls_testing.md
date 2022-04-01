# Testing the "ls" command

## SUT
2020-11 時点の ubuntsu-latest Ubuntu 20.04.3 LTS の ls コマンド

## Test base
* [$man ls](https://github.com/snsk/ls_testing/wiki/man-ls(1))
* Detail page https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html#ls-invocation

## Source code(Coreutils)
* https://github.com/coreutils/coreutils/blob/master/src/ls.c
* argument switch
    * https://github.com/coreutils/coreutils/blob/5e36c0ce078a65c7dac6ac5ebdfb0cf096856427/src/ls.c#L1916

## 設計時メモ
### 重要な動作仕様
* "Later options override earlier options that are incompatible."
* "by default ls lists the contents of directories, not recursively, and omitting files with names beginning with ‘.’"
* "By default, the output is sorted alphabetically, according to the locale settings in effect."

## playground
* https://www.katacoda.com/courses/ubuntu/playground2004
