# Welcome to the Bitcoin XT wiki!

Here are some misc notes on auditing the Windows download.

1. You will need to follow the instructions in doc/gitian-building.md (setting up the VM etc) and then in doc/release-notes.md, to cross-compile the Windows build from Linux. Eventually you should get two files called bitcoin-0.10.0-win64-setup.exe and bitcoin-0.10.0-win32-setup.exe
2. The Windows downloads are code signed. You cannot reproduce this, so grab a program called [FileUnsigner](www.fluxbytes.com/software-releases/fileunsigner-v1-0/) and use it on the EXE setup you downloaded from github. You'll need an unrar tool to extract the download.
3. The resulting binary differs in two places. Grab a hex viewer that can do binary diffs to see them. On MacOS X a good one is called Hex Fiend. Check that the only differences are eight bytes of zeros at the end of the file (this is left over from signature truncation, as EXE/DLL signatures go at the end of the file), and at offset 0xD8 which contains a checksum. There should be no other differences.

Let me know if you try but can't reproduce the build!