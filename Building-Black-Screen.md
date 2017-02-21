# Build instructions for Windows
## Prerequisites
- Windows 7 or higher
- Visual Studio 2013 - [download VS 2013 Community Edition for
  free](https://www.visualstudio.com/downloads/download-visual-studio-vs).
- [Python 2.7](http://www.python.org/download/releases/2.7/) (for node-gyp)
- Node.js

## Getting the Code
```powershell
$ git clone https://github.com/black-screen/black-screen.git
```

## Installing deps
```powershell
$ npm install
```

Also before you can build black-screen you will need to build the module **ptyw.js** with Electron's headers.
You can do that by running the following command in the root folder:
```powershell
$ git clone https://github.com/black-screen/black-screen.git
$ cd node_modules/ptyw.js
$ HOME=~/.electron-gyp node-gyp rebuild --msvs_version="2013" --target=0.33.8 --arch=ia32 --dist-url=https://atom.io/download/atom-shell
```
**Note:** Where --target is the electron version used by black-screen and where --arch is the architecture of the machine, ia32 or x64.

You can also rebuild the module by running: ``$ npm run recompile``

## Building
Actually, Windows is not officially supported, so you will need to build Black Screen by yourself. Since there is no build script, you will need to run this in the command line:
```powershell
$ gulp build
$ electron-packager . 'Black Screen' --overwrite --platform=win32 --arch=ia32 --version='0.33.8' --out='/Applications' --icon='./icon.ico'
```

**Note:** Where --target is the electron version used by black-screen and where --arch is the architecture of the machine, ia32 or x64.