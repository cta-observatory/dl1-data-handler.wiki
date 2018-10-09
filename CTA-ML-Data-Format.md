ImageExtractor receives simulated data (from simtelarray + CORSIKA), loads and calibrates it with ctapipe, then writes it to a custom PyTables HDF5 data format for use with Python-based analysis software. The layout of that output data format is described here.

# File Structure

All files processed using ImageExtractor follow a common internal structure comprising Tables and Folders (at the moment no folders besides the file root are used). Each output HDF5 file corresponds to 1 or more input data files spanning 1 or more runs with the same settings, as described below [here](#file-super-run-properties). In both storage_modes ('tel_type' and 'tel_id'), each .h5 file contains 3 Tables as children of the file root, Telescope_Info, Array_Info, and Event_Info. Their contents are described below in the [Data section](#data). 

For the 'tel_type' storage mode, there is an additional Table as a child of the file root for each telescope type present in the data (each row in Telescope_Info).

### 'tel_type' Storage Mode

* '/' [File]
  * Telescope_Info [Table]
  * Array_Info [Table]
  * Event_Info [Table]
  * {Telescope Type Name} [Table]
  * ...

For the 'tel_id' storage mode, there is an additional Table as a child of the file root for each telescope present in the data (each row in Array_Info).

### 'tel_id' Storage Mode

* '/' [File]
  * Telescope_Info [Table]
  * Array_Info [Table]
  * Event_Info [Table]
  * {Telescope ID} [Table]
  * ...

# Data

Below is a full description of all of the data fields stored in output files (both as attributes and Table columns).

## File (super-run) Properties:

These properties describe all events in a collection of runs from the same production, with the same primary particle type, zenith angle, azimuth angle, and simulated/processed to HDF5 in a single production (using common versions of ImageExtractor, ctapipe, simtelarray, and CORSIKA). They are stored as user attributes of the root node of each PyTables (.h5) file. 

NOTE: Some fields are present in the output files but not yet processed from the data files, which is indicated by "Status" below. 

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

The Array_Info table contains all information pertaining to the layout of the (sub)array corresponding to the data in the file. It describes the telescope ids, types, and positions of each telescope in the array.

| Data Field            | Column Name         | Data Type             | Units | Shape | Example         |
|-----------------------|---------------------|-----------------------|-------|-------|-----------------|
| Array Direction (run) | run_array_direction | Numpy Array (float32) | rad   | (2,)  | [0.,1.22173047] |
| Telescope ID          | tel_id              | uint16                |       |       | 150             |
| Telescope Type        | tel_type            | string                |       |       | SST:CHEC        |
| Telescope x position  | tel_x               | float32               | m     |       | 205.5           |
| Telescope y position  | tel_y               | float32               | m     |       | 158.8999938     |
| Telescope z position  | tel_z               | float32               | m     |       | 5.0             |

## Telescope_Info Table

The Telescope_Info table contains all information about telescope types and their characteristics, including their number of pixels and the relative positions of each pixel in the camera, expressed as an array of x and y coordinates. This can be used when reconstructing the image/mapping it to a 2D array.

| Data Field       | Column Name | Data Type | Units | Shape      | Example       |
|------------------|-------------|-----------|-------|------------|---------------|
| Telescope Type   | tel_type    | string    |       |            | LST:LSTCam    |
| Number of Pixels | num_pixels  | uint32    |       |            | 1855          |
| Pixel Positions  | pixel_pos   | float32   |       | (2,11328)* | [-0.1022,...] |

\* NOTE: The shape of the pixel_pos column is determined by the camera with the largest number of pixels (SCTCam), as the entire column must have a common shape for all rows. Telescope types with fewer than the SCTCam's 11328 pixels have the remainder of their pixel_pos array zero-padded.

## Event_Info Table

The Event_Info table contains a record for each event in the dataset and various characteristics of the event (many from the MC simulation data). 

For the 'tel_type' storage mode, there is one '[]_indices' column for each telescope type and each contains a 1-D array of length corresponding to the number of telescope in the array of that type. They are ordered sequentially by increasing telescope ID. i.e., if there are 4 LSTs in the array with tel_ids 5, 6, 7, and 8, then the 'LST_indices' column will be a 1-D array of length 4. The first position in the array will correspond to the LST w/ tel_id 5, the second to the LST w/ tel_id 6, etc. The value in each array position indicates whether the corresponding telescope triggered (there is a saved image) and, if so, where that image is located in the data file. If the value is 0, then the telescope did not trigger and no image was saved (0 was also set to be the index of a blank/zero-filled image in each image table). If the value is non-zero, then the telescope did trigger and save an image. The number then indicates the row number/index in the corresponding image table (in this case, the 'LST' table) where that image's data can be found.

For the 'tel_id' storage mode the format is similar, except instead of one '[]_indices' column per telescope type, there is one for each telescope/telescope id. Because each telescope ID also has its own image table, the entries in each '[]_indices' column are scalars (not arrays) indicating the index in the corresponding image table where the image can be found. For example, there would be a '50_indices' column corresponding to the telescope with tel_id=50. Each row with a value of 0 in that column would be an event where telescope 50 did not trigger. Each row with a positive index in that column would indicate the row in the '50' table where the saved image data could be found.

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

The image tables correspond each to one telescope (when processed in the 'tel_id' storage mode) or one telescope type (when processed in the 'tel_type' storage mode). They contain the actual data/images (both of integrated charge and peak arrival time) for each telescope for each event. They also contain an index column which maps them back to an event in the Event_info table. The first entry in each image table (index 0) is a blank image provided as a placeholder and does not correspond to a real event.

| Data Field                   | Column Name      | Data Type             | Units            | Shape                    | Example        |
|------------------------------|------------------|-----------------------|------------------|--------------------------|----------------|
| Event Index                  | event_index      | int32                 | index            |                          | 5              |
| Image (integrated charge)    | image_charge     | NumPy Array (float32) | calibrated counts | See information on Telescope_Info table | [0.718...,...] |
| Image (peak arrival channel) | image_peak_times | NumPy Array (float32) | channel num.     | See information on Telescope_Info table | [34.,...]      |
