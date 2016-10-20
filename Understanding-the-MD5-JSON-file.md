## This file (MD5hashes.json) contains the MD5 hashes of multiple game files.

These hashes can be used to do a few things:

* Verify game installation integrity (e.g. make sure files aren't missing/corrupted)
* Check if game is vanilla
* Check if game is 1.0 or 2.0
* Check if correct executable (tp.exe) is installed

This system will (hopefully) greatly simplify the patching process. A description of the file can be found below.

    // NOTE: NONE OF THE MD5 HASHES SHOULD EVER MATCH!

    {
      "Vanilla-Executables": {
        "tp10": "INSERT MD5 HERE", // MD5 hash for the vanilla 1.0 executable
        "tp20": "INSERT MD5 HERE" // MD5 hash for the vanilla 2.0/Gold Edition executable
      },
      "Modified-Executables": {
        "tp": "INSERT MD5 HERE" // MD5 hash for the modified (patched!) executable
      }
    }