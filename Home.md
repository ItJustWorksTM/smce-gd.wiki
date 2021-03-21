Welcome to the smce-gd wiki!

## Setup (with prebuilts)

### Debian-based GNU/Linux
```
sudo apt update
sudo apt install cmake openssl # Install dependencies
curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh \
    | BINDIR=/usr/local/bin sudo sh # Install ArduinoCLI
```
Then, install a C++ compiler (`g++` or `clang` APT package).
Now, go on our [releases page](https://github.com/ItJustWorksTM/smce-gd/releases), and download the latest `.deb` for the compiler you have chosen (GNU is for `g++`).

Install this `.deb` however you'd like; if you do not know how to, the simplest way is to simply invoke `sudo apt install ./path/to/file.deb`

The "SMCE-Godot" application should now be installed and usable from your desktop environment.

### macOS - WARNING: SMCE is only tested on Big-Sur

We recommend using Homebrew to get dependencies; if you do not have it, you can install it by, in the Terminal app, invoking
```
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then, you can install SMCE's dependencies
```
brew install --cask cmake
brew install arduino-cli
# brew install openssl # Uncomment this one if your Apple-provided LibreSSL fails to work with SMCE
```

Now, you need a C++ compiler; it is probably best if you use AppleClang (bad compiler, but found by default by CMake).  
To install AppleClang, invoke the following command in a Terminal:
```
xcode-select --install
```
Note: If you are running macOS Catalina or earlier, you might get a message saying that the software is no longer present on Apple's update servers. In that case, go download the latest stable (non-beta) package on the [Apple Developer Downloads page](https://developer.apple.com/download/more/?name=for%20Xcode).


Finally, go on our [releases page](https://github.com/ItJustWorksTM/smce-gd/releases), and download the latest `.dmg` for your chosen compiler. Open it on your machine, disregard the unknown source warning, and drag-n-drop the SMCE-Godot app into the Applications folder.

Now you can launch SMCE-Godot from Launchpad, or from the Applications folder in Finder.  
See [this Apple support guide](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac) for troubleshooting developer identity barriers.

### Windows

We recommend using Chocolatey to install the dependencies. [Click on this sentence to find the installation guides; the most suitable one is likely "Basic Chocolatey Install".](https://chocolatey.org/courses/installation/installing?method=installing-chocolatey)
_Note: To open an administrative PowerShell, Click Start, type "PowerShell", right-click "Windows PowerShell", and then click "Run as administrator"._

Then, in an administrative PowerShell window, invoke:
```
choco install cmake arduino-cli openssl
choco install visualstudio2019buildtools --package-parameters "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive --locale en-US"
```

Once done, go on our [releases page](https://github.com/ItJustWorksTM/smce-gd/releases), and download the latest `.msi` installer. Run it, disregarding SmartScreen security warning.

You should now find the "SMCE-Godot" app in your start menu.

## Upgrading

To upgrade to a new version of SMCE-Godot, you have very little to do:
- Debian-based GNU/Linux: Uninstall with `sudo apt remove smce_gd`, then install the latest `.deb`
- macOS: Remove SMCE-Godot from the Applications directory, and install the latest `.dmg`
- Windows: Simply download the latest `.msi` and install it; the installer will automatically take care of upgrading. 