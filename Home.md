Requirements:
* Ghidra requires OpenJDK 11, available from HaikuDepot.

Known issues:
* Ghidra misidentifies Haiku binaries as iOS binaries, but works on Linux, macOS, Windows binaries.
* A seven zip native library isn't built when compiling, so it's likely Ghidra can't open .7z files on Haiku.
* Building a jar doesn't include some of the newly-added Haiku-specific files.