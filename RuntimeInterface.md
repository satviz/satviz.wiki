## Runtime

At the very beginning of the visualisation, the initial layout of the graph is calculated based on the clauses of the SAT instance input, meaning the first image you see merely depicts the structure of the instance itself.\
Then, as clauses come in from the producer, they are run through the heatmap and variable interaction graph algorithms to update the underlying graph model. Changes to the heatmap can be seen in real time, but to see updated layout changes, you have to use the "Re-layout" button (see below) proactively. This is due to the fact that the currently used Force-Directed-Graph-Layout algorithm is not suited for incremental changes - in simpler terms, it completely calculates the graph layout from scratch every time.

Clauses are processed in *batches*, meaning updates to the graph happen for `n` clauses at once. This `n` can be configured; it is called **Buffer size** (see below or in the [config documentation]()). Besides that, there is of course also the *frame rate* which determines how many times the graph is rendered per second. One technical detail: satviz doesn't use a "frames/second" value, but rather a "milliseconds/frame" value for this. That value can be configured [ahead of time in a config file](config-docs). By default it is `33`, which is equivalent to roughly 30.3 frames per second. 

## User Interface

The satviz runtime interface consists of two windows: a visualisation window and a control window.\
The visualisation window displays the graph, while the control window lets you adjust parameters that impact the visualisation.

Below you can see an explanation of the different components found in the GUI.

![The satviz user interface](https://user-images.githubusercontent.com/39348311/180600784-3871737c-0a7c-4419-86e8-f54e526da251.png)

1. This is the visualisation window. You can move around by clicking and holding a point with the left mouse button and then moving your mouse. You can also zoom in or out using the scrollwheel. If you ever "get lost" in the visualisation window, use the "Reset Camera" button in the control window.
2. The control window.
3. This setting lets you change the graph's [weight factor](link-to-config-explanation) on the fly. As of right now, this setting is pretty useless, because it doesn't result in a complete recalculation of all the graph's edges, which would be required to get a meaningful result.
4. How many clauses are processed at once (see above). The buffer size essentially determines the "speed" of the visualisation.
5. Heatmap settings. These can be used to adjust heatmap details in real time. "Cold and hot color" are purely cosmetic parameters - they create the colour spectrum for the heatmap. The window size determines how many clauses at a time induce the heatmap.
6. Video recording settings - start, pause, resume and stop recordings of the visualisation window. Recordings will be saved to the [previously set path](link-to-config-explanation-of-video).
7. Resetting the camera moves it to a position where the entire graph will be visible in the window. Re-layouting the graph will re-calculate the graph's layout based on the additional information provided by the clauses that have been received since the last layout calculation.
8. In this section, you can pause the visualisation and/or jump to the state of the visualisation at a specific number of processed clauses. Note that this does not automatically re-layout the graph. I.e., if you want to examine the graph layout at a specific point in time (e.g. for comparison), you should jump to that point and then *also* use the re-layout button.
