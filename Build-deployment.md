# Github releases
- create release with name "Bunny hop version x.x"
- add patch notes
- add windows / linux deployment

# Windows deployment
- switch platform to windows 86_64
- build
- run innosetup wizard

## InnoSetup
- `Create a new script using the Script Wizard`
- Next
- Application Information
  - Application name: `bunnyhop`
  - Application version: `x.x.x`
  - Application publisher: `oneleif`
  - Application website: `http://www.oneleif.com/`
- Application Folder
  - leave as is, hit `next`
- Application files
  - Browse: select the `.exe` you built in unity
  - Add folder: add the `build` folder containing all built files, and select `yes` when it asks to include subfolders
- Application shortcuts:
  - hit `next`
- Application Documentation:
  - hit `next`
- Setup install mode:
  - select `Administrative install mode`
- Setup languages:
  - hit `next` or add some
- Compiler settings:
  - Custom compiler output folder: set this to where you want the build to be put
  - Compiler output base file name: `bunnyhopsetup`
  - Custom Setup icon file: choose the simple oneleif logo
  - Setup password: leave blank
- Inno Setup Preprocessor:
  - check the checkbox
- finish
- upload the build `bunnyhopsetup.exe` to the release

# Linux deployment
- switch platform to linux 86_64
- build
- zip the built project
- upload the zip file to release