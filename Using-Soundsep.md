After loading a project, use soundsep to browse the spectrogram of multiple channels of a file and use detection and segmentation tools.

For our project labeling canary song, we will

1. Create `Source`s for each subject we want to label calls from, and assign them to the microphone channel closest to each

2. Select data using soundsep's built in tools

3. Save and export the data

## 1 Creating a Source

A source represents one source of audio objects in the real world that you want to label data for. It is associated with one of the channels in the project, but that channel can be swapped around if necessary.

Create a new source with `Ctrl+N`, or in the menu `Sources > Add Source...`. 

A new source has been created with a placeholder name and channel. Change the channel by selecting from the dropdown, and change the name by clicking the name. You can delete a source by clicking the source name and clicking "Delete Source".

You may add as many sources as you can, and more than one source can point to the same channel.

## 2 Selecting data

Selecting and segmenting data can be done manually or using tools in the Detect plugin.

To select a section of audio, drag your mouse over a spectrogram. It creates a box that defines a period of time and a range of frequencies.

The segment of audio, clipped in time and bandpass filtered on the box you've drawn, appears live in the bottom right panel.

To play this segment of audio, hit `Spacebar` or the "Play" button in the toolbar. To save this selected section as its own segment, hit the `F` key. The shortcuts can also be found in the menu `Plugins > Segments`.

If you want Soundsep to detect potential audio segments in your selection, hit `W` or go to `Plugins > Detect > Detect in selection`. This will use the amplitude envelope and threshold shown on the right to segment the selected audio range. You can drag the threshold up and own to adjust the detection, or click Reset Threshold to reset the threshold to default (1/2 the mean of the abs of the selected signal).

You can get further fine control by selecting a region of time within the bottom right panel. If you press W or F while a time segment is selected here, your detection or segmentation will apply to the smaller section selected.

## 3 Saving and exporting

Saving can be done with `Ctrl+S` or going to `File > Save`. This saves the Sources you've defined and all segments you've labeled into CSV files located at `PROJECT_ROOT/_appdata/save/segments.csv` and `PROJECT_ROOT/_appdata/save/sources.csv`. Do not edit these unless you know what you're doing.

To export data, go to the menu `Plugins > Export`. This brings up a tool to select which features of the segments you would like to export into a csv table and what you want the table names to be. Timestamps (and samples) can be given in project timestamps or relative to their original files.