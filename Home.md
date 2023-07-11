Welcome to the Odin wiki! Here you will be able to find a collection of information about the [Odin Programming Language](http://www.odin-lang.org/). 


## Contributing

This wiki is open to editing by anyone with a GitHub account. Please open an issue in the Odin issue tracker with the prefix `wiki` if you would like to add, remove or rename any wiki page. 

## Table of Contents

+ [Getting started with Odin](#getting-started-with-odin)
+ [Odin Features and Examples](#odin-features-and-examples)
+ [Community](#community)
+ [Compiler Demos](#compiler-demos)
+ [Community Libraries](#community-libraries)
+ [Platform-Specific Information](#platform-specific-information)
+ [Version History](#version-history)


## Getting started with Odin

Odin is dead-simple to get started with!    
Clone the repository (recommended, `git clone https://github.com/odin-lang/Odin`) or download [the latest release](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip)

#### For Windows...
There's a couple of prerequisites here. First, make sure you have Visual Studio installed; you have to compile Odin from source, and Odin also requires `link.exe` from VS anyway. Also, you'll need to download [a couple of LLVM binaries](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip) and unpack it inside the `bin` folder in your Odin directory. These are used internally by the compiler.

Now, it's time to build Odin and get started! Open the X64 Visual Studio command prompt ([if you don't typically use it, here's how to find it](https://docs.microsoft.com/en-us/dotnet/framework/tools/developer-command-prompt-for-vs)) and navigate to the directory where you downloaded Odin. Run the `build.bat` file, and you should have a successfully built Odin compiler!

To use Odin `link.exe` is required to be in the PATH of the callee as mentioned, this can either be achieved by calling Odin from the X64 Visual Studio command prompt or by calling the vcvarsall.bat (with x64 as an argument) script either in your shell or in your build script.

#### For Mac and *Nix...
For Linux, make sure you have `llvm` and `clang` installed through your package managers. Note that your package manager might provide the LLVM headers in a separate package, which you'll need.   
For macOS, make sure you've installed the Xcode command-line tools (`xcode-select --install`), then install LLVM. If you use [Homebrew](https://brew.sh/), you can run `brew install llvm@14` to do this.

Homebrew will not add LLVM to the PATH, run `echo 'export PATH="/usr/local/opt/llvm@14/bin:$PATH"' >> ~/.bash_profile` to add LLVM to your PATH. Then run `source ~/.bash_profile` to update your PATH variable in the current terminal session.

On newer versions of macOS, some headers are not installed by default. Open `macOS_SDK_headers_for_macOS_*.pkg` in `/Library/Developer/CommandLineTools/Packages/`

Now navigate to the Odin directory in your terminal, use `make`, and you should have a newly-built, fresh Odin compiler!

### Updating the compiler

For a compiler that's in-development like Odin, things move fast. Make sure you keep your compiler up-to-date by running `git pull` and then rebuilding every now and then. (or, if you use releases, redownload and rebuild)

## Odin Features and Examples
- [Binding to C](binding-to-c)
- [Keywords and Operators](keywords-and-operators)
- [Naming Convention](naming-convention)
- [Switch Statements](switch-statements)

## Roadmap
All of this is subject to change at any time.  
This is the overall theme or one of the biggest changes in the version, it most likely isn't the only change/new feature in the version

## Community
- [Odin discord server](https://discord.gg/sVBPHEv)
- [Handmade Network Forum](https://odin.handmade.network/forums)
- [Programming discord server](https://discord.gg/010z0Kw1A9ql5c1Qe)

## Compiler Demos

* First Talk & Demo
	- [Talk](https://youtu.be/TMCkT-uASaE?t=338)
	- [Demo](https://youtu.be/TMCkT-uASaE?t=1800)
	- [Q&A](https://youtu.be/TMCkT-uASaE?t=5749)
* [Composition & Refactorability](https://www.youtube.com/watch?v=n1wemZfcbXM)
* [Introspection, Modules, and Record Layout](https://www.youtube.com/watch?v=UFq8rhWhx4s)
* [push_allocator & Minimal Dependency Building](https://www.youtube.com/watch?v=f_LGVOAMb78)
* [when, for & procedure overloading](https://www.youtube.com/watch?v=OzeOekzyZK8)
* [Context Types, Unexported Entities, Labelled Branches](https://www.youtube.com/watch?v=CkHVwT1Qk-g)
* [Bit Fields, i128 & u128, Syntax Changes](https://www.youtube.com/watch?v=NlTutcLyF64)

## Community Libraries
* [Odin Libs](https://github.com/odin-lang/Odin/wiki/Odin-Libs)

## Platform-Specific Information

  - [Windows](Windows)
  - [Linux](Linux)
  - [Darwin](Darwin)

## Version History