ImageExtractor receives simulated data (from simtelarray + CORSIKA), loads and calibrates it with ctapipe, then writes it to a custom PyTables HDF5 data format for use with Python-based analysis software. The layout of that data format is described here.

# File Structure

All files produced using ImageExtractor follow a common internal structure comprising Tables and Folders (NOTE: at the moment, no folders besides the file root folder are used). Each output HDF5 file corresponds to 1 or more input data files spanning 1 or more runs with the same settings, as described [here](#file-super-run-properties). In both storage modes ('tel_type' and 'tel_id'), each output file contains 3 Tables as children of the file root, Telescope_Info, Array_Info, and Event_Info. Their contents are described below [here](#data). 

### 'tel_type' Storage Mode

For the 'tel_type' storage mode, there is an additional Table as a child of the file root for each telescope type present in the data (each row in Telescope_Info).

* '/' [Folder]
  * Telescope_Info [Table]
  * Array_Info [Table]
  * Event_Info [Table]
  * {Telescope Type Name} [Table]
  * ...

### 'tel_id' Storage Mode

For the 'tel_id' storage mode, there is an additional Table as a child of the file root for each telescope present in the data (each row in Array_Info).

* '/' [Folder]
  * Telescope_Info [Table]
  * Array_Info [Table]
  * Event_Info [Table]
  * {Telescope ID} [Table]
  * ...

# Data

Below is a full description of all of the data fields stored in output files (both as attributes and as Table entries).

## File/Super-run Properties:

Groups of input files containing events/runs with common properties (same production, primary particle type, zenith angle, azimuth angle) and processed using the the same software versions (ImageExtractor, ctapipe, simtelarray, CORSIKA) can be dumped together in a single .h5 outut file. Groups of runs/events which satisfy these criteria are called a 'super-run' and these shared properties (which are the same for all events in a file) are stored as user attributes of the file root of each .h5 file.

NOTE: Some fields below are present in the output files but not actually read from the input data files. These fields, whose values are replaced with a placeholder value of 'None' are indicated in the table by rows with an X in the 'Status' column.

| Data Field                         | Attribute Name     | Datatype              | Units | Status | Example                                                                            |
|------------------------------------|--------------------|-----------------------|-------|--------|------------------------------------------------------------------------------------|
| List of Source Files (Runs)        | runlist            | Python list (string)  |       |        | [gamma_20deg_0deg_srun103-219___cta-prod3_desert-2150m-Paranal-HB9_cone10.h5, ...] |
| Primary Particle Type              | particle_type      | int                   |       |        | 0                                                                                  |
| ImageExtractor Version             | ImageExtractor_ver | string                |       |        | 0.6.0                                                                              |
| CORSIKA Version                    | CORSIKA_ver        | string                |       | X      |                                                                                    |
| simtelarray Version                | simtel_ver         | string                |       | X      |                                                                                    |
| ctapipe Version                    | ctapipe_ver        | string                |       |        | 0.5.3post40                                                                        |
| Site Array                         | prod_site_array    |                       |       | X      |                                                                                    |
| Site Sub-array                     | prod_site_subarray |                       |       | X      |                                                                                    |
| Site Magnetic Field                | prod_site_B_field  |                       | T     | X      |                                                                                    |
| Site Altitude                      | prod_site_alt      |                       | m     | X      |                                                                                    |
| Site Coordinates                   | prod_site_coord    |                       | deg   | X      |                                                                                    |
| View Cone                          | view_cone          |                       | sr    | X      |                                                                                    |
| Zenith Angle                       | zenith             | float64               | rad   |        | 1.22173                                                                            |
| Azimuth Angle                      | azimuth            | float64               | rad   |        | 0.0                                                                                |
| Source Spectral Index              | spectral_index     | float64               |       |        |                                                                                    |
| Minimum (Simulated) Primary Energy | E_min              |                       | TeV   | X      |                                                                                    |
| Maximum (Simulated) Primary Energy | E_max              |                       | TeV   | X      |                                                                                    |

## Array_Info Table

The Array_Info table contains all information pertaining to the layout of the (sub)array used to generate the data in the file. It describes the telescope ids, types, and positions of each telescope in the array.

| Data Field            | Column Name         | Data Type             | Units | Shape | Example         |
|-----------------------|---------------------|-----------------------|-------|-------|-----------------|
| Array Direction (run) | run_array_direction | Numpy Array (float32) | rad   | (2,)  | [0.,1.22173047] |
| Telescope ID          | tel_id              | uint16                |       |       | 150             |
| Telescope Type        | tel_type            | string                |       |       | SST:CHEC        |
| Telescope x position  | tel_x               | float32               | m     |       | 205.5           |
| Telescope y position  | tel_y               | float32               | m     |       | 158.8999938     |
| Telescope z position  | tel_z               | float32               | m     |       | 5.0             |

## Telescope_Info Table

The Telescope_Info table contains all information about the telescope types in the data and their characteristics, including their number of pixels and the relative positions of each pixel in their cameras, expressed as an array of x and y coordinates. This information can be used when reconstructing the image from the 1-D vectors in the image tables.

| Data Field       | Column Name | Data Type | Units | Shape      | Example       |
|------------------|-------------|-----------|-------|------------|---------------|
| Telescope Type   | tel_type    | string    |       |            | LST:LSTCam    |
| Number of Pixels | num_pixels  | uint32    |       |            | 1855          |
| Pixel Positions  | pixel_pos   | float32   |       | (2,11328)* | [-0.1022,...] |

\* NOTE: The shape of the pixel_pos column is determined by the camera with the largest number of pixels (SCTCam), as the entire column must have a common shape for all rows (telescope types). Telescope types with fewer than the SCTCam's 11328 pixels have the remainder of their pixel_pos array zero-padded.

## Event_Info Table

The Event_Info table contains a record for each event in the dataset and various characteristics of the event (many from the MC simulation data). 

When processing data in the 'tel_type' storage mode, the Event_Info will have one '[]_indices' column for each telescope type. Each column stores a 1-D array of integers, with length equal to the number of telescopes of that type in the array. Within each '[]_indices' column, the positions in the array correspond to each telescope, ordered sequentially by increasing telescope ID. For example, if there are 4 LSTs in the array with tel_ids 5, 6, 7, and 8, then the 'LST_indices' column will be a 1-D array of length 4. The first position in the array will correspond to the LST w/ tel_id 5, the second to the LST w/ tel_id 6, etc. The value in each array position indicates whether the corresponding telescope triggered (there is a saved image) and, if so, where that image is located in the data file. If the value is 0, then the telescope did not trigger and no image was saved (0 is also set to be the index of a blank/zero-filled image in each image table). If the value is non-zero, then the telescope did trigger and the corresponding image is saved in one of the image tables. The number then indicates the row index in the corresponding image table (in this case, the 'LST' table) where that image's data can be found. For example, if for event 398, the LST_indices column reads [0 0 212 0], then the LSTs with tel_ids 5, 6, and 8 did not trigger and have no images. The LST with tel id 7 did trigger and its image is found in row 212 of the 'LST' table.

When processing data in the 'tel_id' storage mode the format is similar, except instead of one '[]_indices' column per telescope type, there is one '[]_indices' column for each telescope, labeled by telescope ID. Because each telescope ID also has its own image table, the entries in each '[]_indices' column are scalars (not arrays) indicating the index in the corresponding image table where the image can be found. For example, there would be a '50_indices' column corresponding to the telescope with a tel_id of 50. Each row with a value of 0 in that column would be an event where telescope 50 did not trigger. Each row with a positive index in that column would indicate the row in the '50' table where the saved image could be found.

| Data Field                             | Column Name  | Data Type | Units | Shape                                 | Example        |
|----------------------------------------|--------------|-----------|-------|---------------------------------------|----------------|
| Run ID                                 | run_number   | uint32    |       |                                       | 103            |
| Event ID                               | event_number | uint32    |       |                                       | 1510           |
| Primary Particle Type                  | particle_id  | uint8     |       |                                       | 0              |
| Zenith Angle                           | alt          | float32   | rad   |                                       | 1.157506108    |
| Azimuth Angle                          | az           | float32   | rad   |                                       | 0.050275001    |
| Shower core x-position                 | core_x       | float32   | m     |                                       | -511.958618    |
| Shower core y-position                 | core_y       | float32   | m     |                                       | -169.597915    |
| Height of first interaction            | h_first_int  | float32   | m     |                                       | 30055.20507    |
| Simulated (MC) Primary Particle Energy | mc_energy    | float32   | TeV   |                                       | 0.312576383    |
| Indices of rows in image tables        | []_indices   | int32     |       | See explanation above                 | [0,0,3,4,0...] |

## Image Tables

The image tables are used to store all of the image data 

 to one telescope (when processed in the 'tel_id' storage mode) or one telescope type (when processed in the 'tel_type' storage mode). They contain the actual data/images (both of integrated charge and peak arrival time) for each telescope for each event. They also contain an index column which maps them back to an event in the Event_info table. The first entry in each image table (index 0) is a blank image provided as a placeholder and does not correspond to a real event.

| Data Field                   | Column Name      | Data Type             | Units            | Shape                    | Example        |
|------------------------------|------------------|-----------------------|------------------|--------------------------|----------------|
| Event Index                  | event_index      | int32                 | index            |                          | 5              |
| Image (integrated charge)    | image_charge     | NumPy Array (float32) | calibrated counts | See information on Telescope_Info table | [0.718...,...] |
| Image (peak arrival channel) | image_peak_times | NumPy Array (float32) | channel num.     | See information on Telescope_Info table | [34.,...]      |


# FAQ:

### Q: Which storage mode ('tel_type' or 'tel_id') is preferred?
A: Right now we would recommend that you use the 'tel_type' storage mode, as the 'tel_id' mode is comparatively untested and will also result in a much more complex file structure (more tables) when there are large numbers of telescopes in the data. Furthermore, [ctlearn](https://github.com/ctlearn-project/ctlearn)'s DataLoader is currently designed to work only with the 'tel_type' data format and the DL1_ML1 and MLProto datasets available [here](https://forge.in2p3.fr/projects/cta_analysis-and-simulations/wiki/Machine_Learning_for_Event_Reconstruction) are processed in that format.

### Q: Why isn't event property _____ included in the data format? Can I add _____ ?
A: When this data format was agreed on, it was decided to first include a list of the most obviously useful parameters for training event reconstruction models (the shower core position/arrival direction, the MC energy, the primary particle id). However, the list is certainly not exhaustive. If you have any suggestions for additional data to include in the output files, write up an issue and we would be happy to discuss including it. If you want to modify the included properties, feel free to fork the code and modify it (and submit a PR if you think the change would be useful to others). 

### Q: Why are the images stored in separate tables rather than together with the other fields in the Event_Info table?
A: This was done primarily because PyTables Tables are designed to store rows/entries of a regular size whose fields are specified in advance (via the column shape definitions and data types). When stored in memory, each row is stored as a contiguous block of fixed size. While this works well for event parameters that are present for every event (the MC energy, particle id, etc.), our data has the issue that the amount of data per event can vary widely because varying numbers of telescopes will trigger for each event. If we added columns for telescope images to the Event_Info table, many of these columns would be empty/unneeded for each row, however they would still take up the same amount of space in memory. To avoid this large memory overhead, it was decided to move the images to separate tables whose lengths could vary and which would not require any storage overhead for empty/missing images. The 'indices' columns were then used as a map into those tables to retrieve the image data. This also has the benefit that all images from a given telescope type (for the 'tel_type' storage mode) or a telescope (for the 'tel_id' storage mode) can be found in a single place and easily retrieved with a single read.

### Q: When will the missing fields mentioned [here](#file-super-run-properties) be added?
A: Work has been done by [@morcuended](https://github.com/morcuended) on implementing this in ctapipe.io.event_source, but the timeline for this part of ImageExtractor will depend on the status of [that PR](https://github.com/cta-observatory/ctapipe/pull/655) in [ctapipe](https://github.com/cta-observatory/ctapipe). See [this issue](https://github.com/cta-observatory/image-extractor/issues/14) as well.

### Q: Other questions
A: Please feel free to add issues or message/email the maintainers of this repository directly if you have other questions.

[Bryan Kim](https://github.com/bryankim96), UCLA

[Daniel Nieto](https://github.com/nietootein), Complutense University of Madrid

[Ari Brill](https://github.com/aribrill), Columbia University
