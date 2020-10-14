**Welcome to NYULMC BFX ABC ABL GTC!**

# Accounts, Access, and Permissions Checklist

- [HPC account on phoenix cluster](https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide#Setting_Up)
  - cluster access: `/ifs/data/sequence/results/`
  - cluster access: `/ifs/data/sequence/share/`
  - cluster access: `/ifs/data/sequence/Illumina/production/`
  - Apache web access to results: http://genome.nyumc.org/results/
  - network login for instrument computers (as needed)
  - cluster user groups: `fuse illupro secshare results hpchic gtcsubset`
  - cluster storage quota upgrade

- [BaseSpace account](https://basespace.illumina.com/home/index)

- [GitHub account](https://github.com/join) & join [NYU-BFX group](https://github.com/NYU-BFX) (you've already got this if you're reading this...)



# Connecting to Network Shared Drive

In order to connect to a network drive from your Mac, go to:
- Finder > Go > Connect To Server...

![screen shot 2017-03-28 at 2 12 23 pm](https://cloud.githubusercontent.com/assets/10505524/24420403/c6cbac0e-13c0-11e7-853f-fa530c9fb272.png)

- Enter the address of the shared drive

![screen shot 2017-03-28 at 1 59 12 pm](https://cloud.githubusercontent.com/assets/10505524/24420429/ddf6a3c0-13c0-11e7-978b-7e3705da97b3.png)

The GTC shared directory can be found under: 

- `smb://shares.nyumc.org/Groups/ocs-users-01/Cores (new)/GTC - Genomics Technology Core`


# Printers

GTC Black & White Wet Lab Printer (MSB 308)
- HP LaserJet P2055 with Duplexer (HP_LaserJet_P2055dn_2)

GTC Color Adriana's Office (MSB 307)
- 10.161.20.200
- HP Color LaserJet Pro MFP M177

CHIBI Black & White
- 10.193.37.221

CHIBI Small Color Printer
- 10.193.37.59
- HP LJ 300-400 color M351-M451

AAC residents printer
- 10.182.97.239
- HP LaserJet 600 M601 M602 M603

# Programs to install on your MacBook


## Essentials

[CyberDuck](https://cyberduck.io/?l=en)
- File manager for remote servers; easy access to files on phoenix

[Homebrew](http://brew.sh/)
- Application manager for OS X
- some homebrew downloads you might need:
```bash
brew tap caskroom/cask
brew tap homebrew/science
brew install wget
```

[XQuartz](https://www.xquartz.org/)
- Enables graphical windows for terminal programs running on phoenix, such as IGV, `gedit`, `eog`, etc. 
```
brew cask install xquartz
```

[R](https://cran.r-project.org/bin/macosx/)
- Its R, if you don't know why you need this you're in trouble
```
brew cask install r-app
```

[RStudio](https://www.rstudio.com/products/rstudio/download/)
- interactive IDE for R
```
brew cask install rstudio
```

[IGV](https://software.broadinstitute.org/software/igv/download)
- Genome viewer, allows for visual exploration of genome data

[Python Pip](http://docs.python-guide.org/en/latest/starting/install/osx/)
- Package manager for Python


## Extras

Other useful Homebrew packages
```bash
# some GNU-like utilities that don't ship with macOS bash by default
brew install coreutils

# quick & easy batch image conversion in the Terminal
brew install imagemagick

# manipulation of PDFs
brew install ghostscript

# if you ran into .7z archives or other weird archives you need to extract
brew install p7zip
```

[iTerm2](https://www.iterm2.com/downloads.html)
- Better terminal for OS X

[Anaconda](https://www.continuum.io/downloads), [miniconda](https://conda.io/miniconda.html)
- Pre-compiled binary package manager for Python and other system apps

[MacTeX](http://www.tug.org/mactex/)
- LaTeX PDF typesetting program installation for OS X

Sublime Text editor [[v3](https://www.sublimetext.com/3)], [[v2](https://www.sublimetext.com/2)]
- Text editor optimized for writing code

[Atom Text Editor](https://atom.io/)
- Text editor optimized for writing code. Has lots of add-on packages which are easier to manage & install than Sublime

[The Unarchiver](http://wakaba.c3.cx/s/apps/unarchiver.html)
- File unarchiver for .zip, .tar.gz, etc., files

[Rodeo](https://www.yhat.com/products/rodeo)
- Interactive IDE for Python, similar to RStudio

[PyCharm](https://www.jetbrains.com/pycharm/download/)
- IDE for Python. Tons of features, though it doesn't have inline interactive code execution like Rodeo.

[Scroll Reverser](https://pilotmoon.com/scrollreverser/)
- Reverse scrolling direction of touchpad and/or mouse on Mac

[BetterTouch Tools](https://www.boastr.net/downloads/)
- Customization of touchpad gestures, key combos, and other handy stuff for mac

[Spectacle](https://www.spectacleapp.com/)
- Key-combo window management for Mac

[VirtualBox](https://www.virtualbox.org/wiki/Downloads?replytocom=98578)
- Virtual machines

[Docker](https://docs.docker.com/engine/installation/mac/)
- Docker

[Fetch](http://fetchsoftworks.com/)
- Alternative to CyberDuck for accessing files on remote server. Igor likes this one ~~a lot~~ slightly more than CyberDuck.

[Skitch](https://evernote.com/skitch/)
[Paintbrush](http://paintbrush.sourceforge.net/)
- MS Paint alternative for Mac. Quick & easy image editing. Or just use Preview.

# Setting Up CyberDuck

Assuming you've already got your [HPC account set up](https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide#Setting_Up), you should set up your CyberDuck with a bookmark to phoenix. It should look like this:

<img width="642" alt="screen shot 2017-03-25 at 5 36 15 pm" src="https://cloud.githubusercontent.com/assets/10505524/24327685/b740cea8-11a5-11e7-981c-ca0331f10d03.png">
