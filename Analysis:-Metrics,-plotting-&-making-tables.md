RosEasy has several useful tools for analyzing the results of design projects, such as a plotting GUI and a `make_tables` function. As long as you set up and run filters via the FiltersContainer object (see `standard_params/filters.py`; more detail coming later), no additional work should be required for RosEasy to recognize and help analyze any metrics you are interested in. However, sticking to RosEasy's naming conventions will help make analysis even easier.

### User-defined metrics & naming conventions

**Adding metrics to RosEasy**  

While you are free to implement filters in any way you like, you may find it easiest to work within the protocols established by the default RosEasy scripts. Most metrics you are interested in are likely to be implemented as Rosetta filters. The simplest way to add a Rosetta filter that is not included by default is to make a copy of `filters.py`, place it in `project_params/`, and then add your metric to `project_params/filters.py`. Right now, the easiest way to do this is to write an XML string as if you were using RosettaScripts, place it in the `get_default_filters()` function within the `FilterContainer` object, then use `XMLObjects.static_get_filter(string)` to create a filter object, making sure to append that object to the `filter_objs` list defined within `get_default_filters()`. It would be nice to have a more hassle-free way of adding new filters, ideally by simply placing an XML file in `project_params`, so feel free to add that functionality and create a pull request.

**Naming conventions**  

Once you've added your filter, RosEasy will prepend 'EXTRA_METRIC_' to the user-defined name and add it to the end of the pose, allowing its plotting and table-making functions to parse any metric the user might be interested in. For added clarity in the tables RosEasy makes, you can include `[[-]]` or `[[+]]` in the user-defined filter name; RosEasy will recognize these as metrics where higher (`[[+]]`) or lower (`[[-]]`) numbers are better, and color the tables accordingly.

### Plotting

The command `roseasy plot <input_or_output_dirs>` parses one or more directories full of PDB files and creates a GUI that can plot any metric against any other metric. The first time you run this for a directory it can take a while, but the parsed metrics are saved to the output directory so subsequent commands to plot the same designs will be quick. 

**Basic plotting functionality**

Once the GUI is generated, you will see a scatter plot where each point represents a different PDB file. You can choose which metrics to plot on the X and Y axis using the dropdown menus just below the scatter plot (you may have to resize the window to get these to show). Below that is a field where you can add notes about a given graph/design. These notes are saved automatically.

**Context menus**

If you right-click on one of the points, you will get a menu with several options. You can open the file represented by the point in PyMOL or Chimera (so long as the program is in your $PATH), and you can copy the path to the PDB file (I think this is broken at the moment). Additionally, if you have a file with a `.sho` extension in your workspace's root directory, or any directory directly between the PDB directory and the workspace's root directory, it will show up in the context menu. Clicking on it will cause RosEasy to run that file as an executable with the targeted PDB file as the first argument. In practice, this means you can create a `.sho` file makes a PyMOL session with your design and input models aligned, and any regions of interest colored as you see fit. An example is included and should be copied automatically to your workspace. Note that if you have more than one `.sho` file, this can sometimes break this functionality.

**Plotting multiple designs**

To plot multiple designs, just add each output folder as an argument to the plot command. Pattern expansion also works, eg. `roseasy plot 03_validated_designs/outputs/*`. When plotting multiple output folders, such as each output subdirectory in a ValidationWorkspace, a menu will appear to the left of the plotting area. Selecting a folder from the menu will cause that folder's PDB files to be drawn on the plot. You can select multiple folders at once by using \<SHIFT\> or <CTRL/CMD> while selecting, and points will be colored automatically by their folder.

**Filtering points**

You can open a filter pane by clicking on the `View` menu at the top of the GUI, then selecting `Filter pane`. This pane allows you to add multiple filters and either hide or grey out points that do not pass the filter. Any metric can be used as a filter, and you can select for models that are greater than, less than, or equal to the metric cutoff you set.

**Violin plots**

Sometimes it is more useful to look at the distribution of a single metric for many different designs, rather than a scatter plot of two different metrics for a single design. For this, you can use the command `roseasy violin <ouput_folders>`. Behavior is otherwise similar to the `plot` command.

**Keyboard shortcuts**

`j: next design`  
`k: previous design`  
`i: insert mode (places cursor in text box, allowing you to type notes)`  
`<esc>: default mode (lets you use j and k to scroll designs)`

### Making tables

RosEasy's `make_tables` command creates an excel file that summarizes the best designs in the provided output directory. It can be used with both Design and Validation workspaces but is typically more useful for the latter. The command does not make a row for each structure in the folder; instead, it (a) filters designs based on any metrics the user provides when calling the command, and (b) clusters designs by sequence. Clustering by structure is also possible, and the code is there, but it's disabled right now because it breaks when you have designs of differing lengths. I plan to add it back in as an option at some point, but in the meantime let me know if that's something you need and I can prioritize it.

Once RosEasy has settled on a list of reasonable designs, it creates an excel file summarizing all design metrics, plus a few other things like resfile sequence (the sequence of only the designable positions according to the workspace's resfile) and cluster number. Cells are colored according to how "good" that metric is (see Metric naming conventions), relative to all other picked designs.