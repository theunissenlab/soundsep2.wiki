# Design goals

1. Easy to use and stable GUI for data interaction
2. Additionally functionality provided through a modular, extensible plugin system
3. Abstraction of underlying file structure on disk when reading data
4. Pipeline agnostic, flexible data export system

## Reading data files

One of the goals in this project is to make it easy to read in audio data that is recorded in a variety of ways, but where multiple channels of audio are being recorded simultaneously. I wanted to make a system where most relatively common setups can be loaded with relative ease. 

Some common choices that are made are:

1. Each channel of data may be present in a single, multi-channel .wav file, or spread out across multiple .wav files.
2. Data for a channel may be stored in one continuous file, or it may be broken up in time.

To handle these cases, **SoundSep makes the following assumptions**:

1. All audio is recorded at the same sampling rate
2. All channels are always present (i.e. for any given time t, there is one sample from each of the k channels)
3. All channels are chunked ("`Block`ed") at the same time (i.e. if a file is broken up in time, they all are broken up at the same times)

If your data does not satisfy these conditions, you will need to massage your data to fit (e.g. resampling to satisfy point 1).

## Project, Blocks, and AudioFiles

SoundSep uses a hierarchical file/data structure to help abstract references to actual data files during program operation, but keeps those references handy for exporting later on.

![Figure of Data Hierarchy]()

The `Project` is the primary abstraction that is used in the program. It knows about `Blocks` of data, which are simultaneously recorded audio files, but lets the user query from one continuous index.

Each .wav file on disk is represented by an `AudioFile` that points a path and and stores sampling rate, length (number of frames), and number of channels. Each `Block` contains a list of `AudioFiles`, and it is required that all the contained `AudioFiles` share the same sampling rate and number of frames. (A `Block` can be initialized with uneven frame counts if `fix_uneven_frame_counts` is set, which will artificially truncate file reading in each block to the shortest file in the block). Each channel in each file is represented as a single channel in the Block, and the Block can unambiguously refer to its channels by a tuple of `(AudioFile, int)`.

The `Project` is what links the Blocks together. It knows how the blocks link to each other (the order) and also whether they should be considered to be continuous in time. The last requirement of the Project is that the channel ordering in each block is consistent. Since only the Project knows about all the Blocks at once, consistency is enforced when the Project is first created. This ordering function will utilize filenames and file naming convention.

## Indexing

Soundsep requires that all audio data be sampled at the same rate, so indexing is a bit simpler. However, there is still the chance for confusion between indexes relative to the Project as a whole or to an individual Block. To help with this issue, the `Project` provides methods for reading data by ProjectIndex or BlockIndex objects, which define an index relative to the Project or a Block, respectively. You can translate between the two with the `Project.to_project_index()` and `Project.to_block_index()` methods, but typically you cannot combine the two.

### Users

Users will be responsible for preparing and organizing their data files so that they can be read by the program. They will need to name files in a way that a simple template can be defined (e.g. "Recording_{}_{timestamp}_ch{n}.wav" template corresponding filenames like "Recording_Gre88M_012456789_ch2.wav". Then format keys that define block identity (in this example, `timestamp`), and channel ordering (in this example, `ch`) are defined. Soundsep will take care of the rest.

An example of a configuration a user might have to set up
```yaml
filename_pattern: "Recording_{}_{timestamp}_ch{n}.wav"
block_keys: ["timestamp"]
channel_keys: ["ch"]
```

### Developers

Those who want to create plugins or modify the code for specialized projects will need to be able (1) access/load data through the `Project` data structure, as well as access references to Blocks and AudioFiles that refer to when and where events occur.