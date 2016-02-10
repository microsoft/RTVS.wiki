RTVS is an open-source project, and our intent is for others to be able to easily obtain, modify and rebuild the sources. This page provides the instructions necessary 

## Cloning

First, you will require a local copy of our Git repository. It can be cloned from [https://github.com/Microsoft/RTVS.git](https://github.com/Microsoft/RTVS.git). (If you're behind a corporate firewall you may need to enter your proxy settings.)

If you intend to contribute back to RTVS, you should [Create a Fork](https://github.com/Microsoft/RTVS#fork-destination-box) and use the source URL provided there. Pull requests associated with an issue or feature request are the preferred way for making contributions.

## Prerequisites

The following list of software is required in order to build RTVS from source. All of these are required for a complete build, though a complete build is not required to be able to contribute (a later section will outline the projects that may be omitted when building RTVS).

**Software** | **Download**
----- | -----
Visual Studio 2013 **OR** Visual Studio 2015 | Free Community Editions: http://visualstudio.com
Visual Studio SDK | For [VS 2013](https://www.microsoft.com/en-us/download/details.aspx?id=40758) The SDK for VS 2015 is available in the VS 2015 installer
Azure SDK for .NET | [Downloads](http://azure.microsoft.com/en-us/downloads/archive-net-downloads/)
Visual Studio Test Host | [VSTestHost Releases](https://github.com/Microsoft/VisualStudio-TestHost/releases)
PowerShell 3 (if using Windows 7) | [Download](http://www.microsoft.com/en-us/download/details.aspx?id=34595)  (see [blog post on picking the right installer](http://blogs.technet.com/b/heyscriptingguy/archive/2013/06/02/weekend-scripter-install-powershell-3-0-on-windows-7.aspx))

Note that you need at least Community Edition of either Microsoft Visual Studio 2013 or 2015. In general, RTVS should be built using the same year version of Visual Studio it is going to be run in, but can be built with Community, Professional or higher. 

You must check the *"C++"* checkbox when installing Visual Studio, because the C++ compiler is required for compilation.

An existing RTVS installation will interfere with the build process, so if you have already installed RTVS you should uninstall it.

Finally you'll need to disable strong name verification for the R Tools binaries. //?TBD: what else is relevant?

### Building with MSBuild

RTVS can be built from the Visual Studio Command Prompt by typing

```
msbuild R\R.sln    //TBD: confirm cmd

in your cloned directory. This will not install RTVS into the VS Experimental hive, create an installer or affect your main VS installation. Building should complete with zero warnings or errors.

![MSBuild](Images/MSBuild1.png)

To build using the Release configuration, which produces optimized code, type:

```
msbuild R\R.sln /p:Configuration=Release
```

in the cloned directory. As above, this does not create an .msi file or install PTVS into the VS Experimental hive.

![MSBuild](Images/MSBuild2.png)

To build and deploy to the Experimental hive from the command line, add the following properties:

```
msbuild R\R.sln /p:DeployExtension=true /p:RegisterOutputPackage=true
```

The VS Experimental hive can be started from the Start menu or by typing

```
devenv /rootSuffix Exp
```

at the Visual Studio Command Prompt.

![DevEnv Exp](Images/RunExperimentalHive.png)

### Building with Visual Studio

**R.sln** can be opened and built in Visual Studio using the **Build Solution** command. To debug, ensure that **R** is selected as the startup project and use F5 to run PTVS inside of the VS Experimental hive. If an error appears rather than a new instance of VS, ensure the **Project|Debug** settings are correct.

![R in Solution Explorer](Images/SolutionExplorerPythonTools.png)

![R Debug Settings](Images/DebugSettingsPythonTools.png)

Building in Visual Studio may produce a number of warnings related to potentially incompatible assemblies and missing references. As long as all projects build successfully, these warnings are benign and can be ignored.

If you already have PTVS installed for all users then you will get an error while compiling. The solution is to uninstall PTVS, or to reinstall it for the current user only. To install for the current user, install from the command line using:

```
msiexec /i PythonToolsInstaller.msi ALLUSERS=""
```

Note that this is an unsupported configuration for PTVS and some features may not behave correctly.

### Running Automated Tests

PTVS contains a large number of automated tests, including a mix of UI-based tests (which will start another VS, take control of your mouse, etc.) and non-UI tests. Some of the UI-based tests may fail intermittently or interfere with each other, while some tests may make incorrect assumptions about your system configuration (such as the availability of certain versions of Python). It is best to select the tests you need from the **Test Explorer** window and supervise them as they run.

![Test Explorer](Images/TestExplorer.png)

### Building the Installer

The simplest way to build the installer is to run the release script `Python\Setup\BuildRelease.ps1` with PowerShell. This script produces an installer for each supported and available version of Visual Studio, with an automatically generated version number, and archives the source code, binaries, symbols, and installers into an output directory.

From PowerShell:

```
Python\Setup\BuildRelease.ps1 D:\PTVS_out -skiptests
```

Or, from a regular command prompt:

```
powershell -ExecutionPolicy Unrestricted Python\Setup\BuildRelease.ps1 D:\PTVS_Out -skiptests
```

![Build Release](Images/BuildRelease.png)

The output directory will contain VS 201x\Debug and VS 201x\Release folders (for each installed VS version) and a Sources folder. The Debug and Release directories will contain the installers, and the top level will contain all the release installers. This is the same script which we use to builds releases of PTVS, so you'll get an installer which works just like the released versions. However, unless you sign the binaries with your own code signing certificate, the installer will only work if the **EnableSkipVerification.reg** (or **EnableSkipVerificationX86.reg**) file has been merged into the registry on the destination computer.

To build RTVS for Visual Studio 2010 and/or Visual Studio 2012, you should provide `-vstarget 10.0, 11.0`, as these versions are now disabled by default. You are also likely to encounter build errors as we are no longer testing changes against these versions.

The script provides many more options. From PowerShell, type `Get-Help .\BuildRelease.ps1` for more information and `Get-Help .\BuildRelease.ps1 -examples` for some examples.