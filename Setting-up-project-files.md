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
 |
  -> audio_files/
```

Copy or move your data files into the folder NewProject/audio_files (nested folders are okay). If you have simultaneously recorded data across multiple files, make sure each group of simultaneous files are either contained in their own folders or share a common part of their filenames (for us, typically this would be a timestamp of the recording).

Now, the folders might look like this

```
NewProject/
|
 -> audio_files/
    |
     -> 2018_02_11 16-31-00/
     -> 2018_02_11 16-31-00/
     -> 2018_02_11 16-31-00/
```

