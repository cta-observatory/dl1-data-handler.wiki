# File Structure

# Data Fields

## File (super-run) Properties:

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