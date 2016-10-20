Golden Ticket and it's patches uses a JSON file to determine what the version of the patch files (and launcher itself) is downloading. This JSON file can be found in the [main Golden Ticket repo]().

Below is a reference for understanding how the file works. It's currently very simple, but it might be expanded upon in the future.

    // Note that none of the version numbers need to match each other!

    {
      "Launcher-Version": "1.0", // Version for the launcher.
      "Vista_Patch-Version": "1.0", // Version for the Vista/Windows 7 patch
      "Modern_Patch-Version": "1.0" // Version for the Windows 8.x/10 patch
    }