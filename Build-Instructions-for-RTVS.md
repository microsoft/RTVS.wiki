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