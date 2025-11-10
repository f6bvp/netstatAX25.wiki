**netstatAX25** reports AX.25 active connexions like netstat --ax25 net-tools application.
Having its own parse function to analyze and report /proc/net/ax25 file content it does not use AX.25 library.
It can read both present proc/net/ax25 format without header and new format with header and more readable display that has been proposed to Linux ham community.
There is a procutils utility patch to AX.25 library that is able to read both formats. Old format reading is still in release canditate state.
See : https://github.com/f6bvp/procutils-test
with _procutils.c_ source and procax25.c main application to demonstrate AX.25 library use.

73 de Bernard, f6bvp / ai7 bg
