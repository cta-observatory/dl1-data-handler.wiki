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
| Site Magnetic Field                | prod_site_B_field  | Python                | T     | X      |                                                                                    |
| Site Altitude                      | prod_site_alt      |                       | m     | X      |                                                                                    |
| Site Coordinates                   | prod_site_coord    | Python list (float64) | deg   | X      |                                                                                    |
| View Cone                          | view_cone          |                       | sr    | X      |                                                                                    |
| Zenith Angle                       | zenith             | float64               | rad   |        | 1.22173                                                                            |
| Azimuth Angle                      | azimuth            | float64               | rad   |        | 0.0                                                                                |
| Source Spectral Index              | spectral_index     | float64               |       |        |                                                                                    |
| Minimum (Simulated) Primary Energy | E_min              | float64               | TeV   | X      |                                                                                    |
| Maximum (Simulated) Primary Energy | E_max              | float64               | TeV   | X      |                                                                                    |

## Array_Info Table

The Array_Info table contains all information pertaining to the layout of the (sub)array corresponding to the data in the file. It describes the telescope ids, types, and positions of each telescope in the array.

| Data Field            | Column Name         | Data Type             | Units | Shape | Example         |
|-----------------------|---------------------|-----------------------|-------|-------|-----------------|
| Array Direction (run) | run_array_direction | Numpy Array (float32) | rad   | (2,)  | [0.,1.22173047] |
| Telescope ID          | tel_id              | uint16                |       |       | 150             |
| Telescope Type        | tel_type            | string                |       |       | SST:FlashCam    |
| Telescope x position  | tel_x               | float32               | m     |       | 205.5           |
| Telescope y position  | tel_y               | float32               | m     |       | 158.8999938     |
| Telescope z position  | tel_z               | float32               | m     |       | 5.0             |

## Telescope_Info Table

The Telescope_Info table contains all information about telescope types and their characteristics.

| Data Field       | Column Name | Data Type | Units | Shape      | Example       |
|------------------|-------------|-----------|-------|------------|---------------|
| Telescope Type   | tel_type    | string    |       |            | LST:LSTCam    |
| Number of Pixels | num_pixels  | uint32    |       |            | 1855          |
| Pixel Positions  | pixel_pos   | float32   |       | (2,11328)* | [-0.1022,...] |

* NOTE: The shape of the pixel_pos column is determined by the camera with the largest number of pixels (SCTCam), as the entire column must have a common shape for all rows. Telescope types with fewer than the SCTCam's 11328 pixels have the remainder of their pixel_pos array zero-padded.

## Event_Info Table

The Event_Info table contains a record for each event in the dataset and various characteristics of the event (many from the MC simulation data). 



## Image Tables

The image tables correspond each to one telescope (when processed in the 'tel_id' storage mode) or one telescope type (when processed in the 'tel_type' storage mode). They contain the actual data/images (both of integrated charge and peak arrival time) for each telescope for each event. They also contain an index column which maps them back to an event in the Event_info table. The first entry in each image table (index 0) is a blank image provided as a placeholder and does not correspond to a real event.

| Data Field                   | Column Name      | Data Type             | Units            | Shape                    | Example        |
|------------------------------|------------------|-----------------------|------------------|--------------------------|----------------|
| Event Index                  | event_index      | int32                 | index            |                          | 5              |
| Image (integrated charge)    | image_charge     | NumPy Array (float32) | calibrated counts | See information on Telescope_Info table | [0.718...,...] |
| Image (peak arrival channel) | image_peak_times | NumPy Array (float32) | channel num.     | See information on Telescope_Info table | [34.,...]      |
