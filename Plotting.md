We have support for generating R plots as part of the interactive programming experience.  Here's a command that generates a simple linear XY plot:

`> plot(1:100)`

It creates a new Visual Studio **R Plot** window that contains the plot figure:

[Linear plot](https://github.com/Microsoft/RTVS/wiki/plot-1to100.PNG)
 
Since the plot window is a Visual Studio tool window, it supports all of the standard tool window operations such as tearing off the window into its own top level window:

[Plot window](https://github.com/Microsoft/RTVS/wiki/plot-window.PNG)
 
Docking it in various parts of the IDE:

[Plot window docked](https://github.com/Microsoft/RTVS/wiki/plot-window-docked.PNG)
 
The plot window will resize the contained plot as the window is resized:

[Plot window resized](https://github.com/Microsoft/RTVS/wiki/plot-window-resized.PNG)

The current implementation just re-hosts the plot window. 
//TBD: are we sharing the spec or does the following need to be cut?
For details, see the functional spec for the production level behavior of the plot window.
