SoundSep tries to be flexible with how your data is organized.

It currently only supports reading WAV files, but in theory it could be used for any audio file type that the [`SoundFile`](https://pypi.org/project/SoundFile/) package supports.

The primary steps are:

1. Creating a project folder and putting your WAV files in a sub-directory of that folder with a naming pattern that SoundSep can use to group simultaneously recorded files

2. Generating a `soundsep.yaml` config file that tells SoundSep where to find the WAV files

3. Opening the folder containing the `soundsep.yaml` file

### 1. Creating the project folder

Create a folder for your new project. We'll call it `NewProject`. This is where SoundSep will look for a configuration file, as well as save and export data.

Within that folder, make a subdirectory, for example `audio_files`. Your project folder should now look like

```
NewProject/
 - audio_files/
```

Copy or move your data files into the folder NewProject/audio_files (nested folders are okay). If you have simultaneously recorded data across multiple files, make sure each group of simultaneous files are either contained in their own folders or share a common part of their filenames (for us, typically this would be a timestamp of the recording).

Now, the folders might look like this:

```
NewProject/
 - audio_files/
   - 2018_02_11 16-31-00/
     - ch0.wav
     - ch1.wav
     - ch2.wav
   - 2018_02_12 16-31-00/
     - ch0.wav
     - ch1.wav
     - ch2.wav
   - 2018_02_12 08-31-00/
     - ch0.wav
     - ch1.wav
     - ch2.wav
```

## 2. Generating the config

Next, we'll use SoundSep's config generation tool to define a way that the files can be grouped properly

We launch SoundSep (`sep run`, when you are in the environment you installed SoundSep in) and click "Create Project" to launch the config generator.

#### Step 1

On the left, you will be able to select a base folder where SoundSep will start looking for WAV files. We will click it and choose the `NewProject/audio_files/` directory named above.

On the right, we see every WAV file that SoundSep has found so far. It hasn't found anything, because all the WAV files are actually in subdirectories. Once we check the box labeled "Search recursively", immediately the panel on the top right populates with all the WAV files and some metadata about each.

#### Step 2

In Step 2, we can now define a filename template pattern to tell SoundSep how to group our files. We use `{curly}` `{braces}` to capture variables in the filename templates - note that the variable names must start with a letter a-Z. If you are familiar with Python, it will essentially do a reverse string format on each file path.

For this example project, we will define the filename template to be

```
{date} {time}/ch{channel}.wav
```

Note: 

- I leave off `audio_files` from the template since that is already defined in the base directory from step 1, and the filename template is relative to that.

- I could have also defined the template with fewer variables as `{timestamp}/ch{channel}.wav` or more as `{year}_{month}_{date} {hour}-{minute}-{second}/ch{channel}.wav`, or even ignored the entire top level directory with an empty `{}` like `{}ch{channel}.wav`. It all depends on how you want to group your data.

#### Step 3

After clicking Next, step 3 shows the variables extracted from the template and the option to assign them either as "Block Key"s or "Channel Key"s.

* Block Keys define simultaneously recorded files (aka "Blocks"). Files that share the same values for variables assigned as Block Keys will be assumed to have been recorded simultaneously.

* Channel Keys defined how files are organized within Blocks. Files within a block are sorted by their Channel Keys so that the channel numbering is consistent. Every block must have the same set of channel keys found in the WAV files contained in them.

Here, since the timestamp determines which files were recorded simultaneously, we define `date` and `time` as our Block Keys and `channel` as our only Channel Key. Note that we needed to define date and time together, since the date or time alone are not sufficient to distinguish files that may have been recorded at the same time on different days, or on the same day at different times.

On the Project Files view on the right, you should see the files grouped into their Blocks, and how SoundSep will assign channel numbers to the channels in each file in a block.

Any errors in parsing file paths will be shown in the bottom right panel.

#### Create config

Next we click create config, which will prompt us to save our settings into a config file. Locate our project directory and save the config as `soundsep.yaml` within the project directory. The project directory will now look like this:

```
NewProject/
 - audio_files/
   - 2018_02_11 16-31-00/
   - 2018_02_12 16-31-00/
   - 2018_02_12 08-31-00/
 - soundsep.yaml
```

And inside the soundsep.yaml file there will be some keys you should recognize:

- audio_directory
- recursive_search
- filename_pattern
- block_keys
- channel_keys

These keys will tell SoundSep how to reliably access your data files. Note that changing the organization of your data from this point on will confusing SoundSep!




