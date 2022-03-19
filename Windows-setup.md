### WARNING: SMCE has not been tested on Windows < 10

### (Since SMCE-gd v1.3.3-rc1)

## Step 1: Grab ClangVcrt+CMake

Simply open a PowerShell console and invoke the following script:
```ps1
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iwr https://github.com/ItJustWorksTM/libSMCE/releases/download/vignore/InstallToolchain.ps1 -UseBasicParsing | iex
``` 

Once you see "Setup successful", you can skip directly to [step 2](#step-2-install-smce-godot).

## Step 2: Install SMCE-Godot

Once done, go on our [releases page](https://github.com/ItJustWorksTM/smce-gd/releases), and download the latest `.msi` installer. Run it, disregarding SmartScreen security warning (see [this picture](https://openmindsoftware.org/wp-content/uploads/smartscreen-1024x484.png) if you do not know how to ignore SmartScreen once).

## Step 3: Contemplate success

You should now find the "SMCE-Godot" app in your start menu.