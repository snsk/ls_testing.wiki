# lsコマンドのテスト設計

## SUT
2020-11 時点の ubuntsu-latest Ubuntu 20.04.3 LTS の ls コマンド

## Test base
* [$man ls](https://github.com/snsk/ls_testing/wiki/man-ls(1))
* Detail page https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html#ls-invocation

## Source code(Coreutils)
* https://github.com/coreutils/coreutils/blob/master/src/ls.c