1. 要在docker中用gdb, 以及使用readline:
docker run --cap-add=SYS_PTRACE --security-opt seccomp=unconfined --name cpython -it --detach-keys="ctrl-@" winchua/cpython bash