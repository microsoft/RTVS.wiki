Quick answer
============

PTVS 2.2 is installed in:

```
%ProgramFiles(x86)%\Microsoft Visual Studio <VS version>\Common7\IDE\Extensions\Microsoft\Python Tools for Visual Studio\2.2
```

A registry value `InstallDir` containing the full installation directory is stored at:

```
(64-bit Windows) HKEY_LOCAL_MACHINE\Software\Wow6432Node\Microsoft\RTools\<VS version> //confirm
(32-bit Windows) HKEY_LOCAL_MACHINE\Software\Microsoft\RTools\<VS version>       //confirm
```

where `VS version` is `14.0`, `12.0`, `11.0` or `10.0`. See below for full installation paths.

All Users
=========

By default, PTVS is installed for all users on the computer. Full installation paths for all released versions are shown below. (For 32-bit versions of Windows, replace `%ProgramFiles(x86)%` with `%ProgramFiles%`.)

**RTVS Version** | **VS Version** | **Path**
----- | ----- | -----
1.0 | 2015 | `%ProgramFiles(x86)%\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\Microsoft\R Tools for Visual Studio`
1.0 | 2013 | `%ProgramFiles(x86)%\Microsoft Visual Studio 12.0\Common7\IDE\Extensions\Microsoft\R Tools for Visual Studio`