We have support for generating R plots as part of the interactive programming experience.  Here's a command that generates a simple linear XY plot:

`> plot(1:100)`

It creates a new Visual Studio **R Plot** window that contains the plot figure:

[Linear plot](https://github.com/Microsoft/RTVS/wiki/plotting-1to100.PNG)
 
Since the plot window is a Visual Studio tool window, it supports all of the standard tool window operations such as tearing off the window into its own top level window:

[Tear off window](https://github.com/Microsoft/RTVS/wiki/plotting-tear-off-window.PNG)
 
Docking it in various parts of the IDE:

[Doc window](https://github.com/Microsoft/RTVS/wiki/plotting-dock-window.PNG)
 
The plot window will resize the contained plot as the window is resized:

[Resize window](https://github.com/Microsoft/RTVS/wiki/plotting-resize-window.PNG)

The current implementation simply re-hosts the plot window. 
//TBD: are we sharing the spec or does the following need to be cut?
For details, see the functional spec for the production level behavior of the plot window.
