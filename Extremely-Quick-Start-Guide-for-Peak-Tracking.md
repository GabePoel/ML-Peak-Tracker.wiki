The quickest, easiest, and _usually_ the most effective way to do peak tracking is to do a `color_selection`.

```python
from peak_finder.live_fitting import color_selection
from peak_finder.fit_lorentz import parameters_from_selections
from peak_finder import utilities as util

data_files = util.import_tdms_files()
selections = color_selection(data_files)
tracked_peaks = parameters_from_selections(selections)
```

The `import_tdms_files()` call creates a list of `Data_File` objects from the chosen directory. These then get passed into `color_selection` which opens the following window.

![](./images/color_1.png)

This is a color plot of imported files, but likely drastically scaled down to load faster and be easier to manipulate. You can change the resolution or the color map of the plot by passing `x_res`, `y_res`, and `cmap` into `color_selection`. Default values are `x_res=1000`, `y_res=100` and `cmap="cool"`. From here you can just zoom in around the path of some peak and select around to highlight it. There's no button to activate the selector, it's on by default.

![](./images/color_2.png)

If you're not 100% satisfied with your selection, you can press the control key to move around old vertices or the escape key to start over. When you're satisfied with your selection, either hit return/enter or click on "Another!" to start selecting a new peak. 

![](./images/color_3.png)

This turns the previously selected peak blue and saves it so it can no longer be interacted with. If you're trying to select around peaks that overlap and get frustrated with seeing all the selections, you can hit the spacebar or click "Toggle Selections" to turn on/off the display of all the previous selections made. You can select as many paths as you like.

![](./images/color_4.png)

When you're satisfied with your work, click "Done." You don't have to worry about the output, but it's a dictionary of regions corresponding to all of the different temperatures and peaks selected. You can just pass this into `parameters_from_selections`, sit back, and wait for the program to fit to your peaks. Depending on how many peaks you select and how many original tdms files there were, this can take quite a while. So, grab a book or stress about over getting something else done in the meantime while you watch the loading window slowly tick by.

![](./images/color_5.png)

When the fittting is done, the output is a 3D array of parameters. The columns and rows are just like the 2D parameter arrays. But, each "table" is a different temperature step. So, if we want to plot the center frequency of the Lorentzians from the example above, we could just use the code below.

```python
x = util.get_temperatures(data_files)
for i in range(0, len(tracked_peaks[0])):
    y = tracked_peaks[...,i,1]
    plt.plot(x, y)
```

And this spits out the following plot.

![](./images/color_6.png)

And since the parameters are preserved in full, we can also see their amplitudes, full widths at half maximum, or phases just as easily.

![](./images/color_7.png)

The phases above may _look_ like they jump around. But, that's just because they're shown modulo 2 pi.

### Other Assorted Features and Keyboard Shortcuts

In the day since the Extremely Quick Guide was written, several other useful features have been added.

![](./images/color_8.png)

You can click "Toggle Enhance!" or press "e" to turn on/off Enhance! mode. This enables you to click and drag a rectangular region that gets re-rendered at the maximum resolution. 

![](./images/color_9.png)

It also re-normalizes the color map over this region to reveal things that might have been too small to reveal in genera.

![](./images/color_10.png)

Enhance! mode stays active until you toggle it off. So you can trace out many small regions in one go. If you enhance completely over a region that has already been enhanced then the original region is un-rendered to keep things snappy.

![](./images/color_11.png)

If you enhance so much that things start feeling getting too slow, you can click "(Un)Enhance!" or press "x" to un-render all the enhanced areas. But be warned, they are forgotten. You'll have to manually re-enhance them.

You can also fit over a 2D cross section of the color map by clicking "Preview Parameters" or pressing "p." Clicking "Inspire Me!" also does this, but it uses machine learning to try and predict where the Lorentzians are before opening the preview.

![](./images/color_12.png)

Finally, you can pass some fitted parameters _back into color selection_ to see how the fits look over the color plot. For example:

`selections = color_selection(data_files, parameters=tracked_peaks)`

![](./images/color_13.png)

The parameters are included in the outputted selections. So, if you then fit over any new selections the output is a combined 3D array with both the old and new parameters.

### All Keyboard Shortcuts

| Mode | Shortcut | Action |
| :--- | :------- | :----- |
| Any | "a" | Activate tracer mode in color selection. Add peak in live selection. |
| Any | "c" | Commit the current tracing to frequencies. |
| Any | "d" | Delete peak in live selection. |
| Any | "e" | Toggle Enhance! mode. |
| Any | "f" | Reload the canvas. |
| Any | "h" | Reset the view to fit all temperatures and frequencies. |
| Any | "i" | Activate "Inspire Me!" |
| Any | "m" | Turn on the panning tool. |
| Any | "o" | Enable trace smoothing. |
| Any | "p" | Open parameter preview. |
| Any | "q" | Quit color or live selection. |
| Any | "r" | Pre-render the current selections or toggle quick render. |
| Any | "s" | Save the color selection (also enables auto-sace). |
| Any | "x" | Turn off enhancements. |
| Any | "z" | Turn on the zoom tool. |
| Any | "y" | Show a little debug info. |
| Any | "space" | Toggle display features. |
| Any | "up" | Raise components or view different peak. |
| Any | "down" | Lower components or view different peak. |
| Any | "left" | Raise projection or pan along peak's path. |
| Any | "right" | Lower projection or pan along peak's path. |
| Selection | "enter" | Save current selection. |
| Selection | "escape" | Restart current selection. |
| Selection | "control" | Edit vertices in current selection. |
| Enhance! | "shift" | Draw square area. |
| Enhance! | "escape" | Restart drawing enhanced area. |
| Enhance! | "control" | Draw enhanced area from center point. |