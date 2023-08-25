# MATLAB issue for macOS, mexmaci64 cannot be opened because the developer cannot be verified

When you try to use ExploreASL on macOS Catalina or later, you may get an error like

```matlab
"spm_existsfile.mexmaci64" cannot be opened because the developer cannot be verified.
macOS cannot verify that this app is free from malware.
```

![Example mexmaci64](https://github.com/ExploreASL/ExploreASL/assets/40172631/0e6efd01-5b5f-43aa-84a8-383b1fba86df)


or a similar error for another mex file that is included with ExploreASL.

If you trust the source where you have downloaded ExploreASL, 
You can resolve these errors for all mex files at once by opening a terminal and typing

```bash
sudo xattr -r -d com.apple.quarantine <path to ExploreASL>

sudo find <path to ExploreASL> -name \*.mexmaci64 -exec spctl --add {} \;
```

where `<path to ExploreASL>` is the path to ExploreASL where you have copied Fie. Following `sudo` you will have to give your administrator password.

The first command removes all ExploreASL files from [quarantaine](https://derflounder.wordpress.com/2012/11/20/clearing-the-quarantine-extended-attribute-from-downloaded-applications/), the second adds a [Gatekeeper exception](https://osxdaily.com/2015/07/15/add-remove-gatekeeper-app-command-line-mac-os-x/) to all mex files.

This wiki entry was inspired by the wiki entry on the same topic from [FieldTrip](https://www.fieldtriptoolbox.org/faq/mexmaci64_cannot_be_opened_because_the_developer_cannot_be_verified/)