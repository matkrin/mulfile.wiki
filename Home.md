## Properties of a MulImage object


| Property       | Type                | Description                                                                         |
|----------------|---------------------|-------------------------------------------------------------------------------------|
| img_num        | int                 | Number of the image in the file (starting at 1)                                     |
| img_id         | str                 | Filename without extension with underscore and img_num                              |
| size           | int                 |                                                                                     |
| xres           | int                 | Resolution in x-direction (in pixels)                                               |
| yres           | int                 | Resolution in y-direction (in pixels)                                               |
| zres           | int                 |                                                                                     |
| datetime       | datatime.datetime   | Datetime of image acquisition (YYYY-MM-DD hh:mm:ss)                                 |
| xsize          | int                 | Size of the image in x-direction (in nm)                                            |
| ysize          | int                 | Size of the image in y-direction (in nm)                                            |
| xoffset        | int                 | Offset of the image in x-direction from (0, 0) (in nm)                              |
| yoffset        | int                 | Offset of the image in y-direction from (0, 0) (in nm)                              |
| zscale         | int                 |                                                                                     |
| tilt           | int                 | Rotation of x-scan-direction (in degree)                                            |
| speed          | float               | Image acquisition time (in seconds)                                                 |
| line_time      | float               | Time for one scan line (in milliseconds)                                            |
| bias           | float               | Bias Voltage (in mV)                                                                |
| current        | float               | Tunneling Current Setpoint (in nA)                                                  |
| sample         | str                 | Sample name as prompted when saving the image                                       |
| title          | str                 | Title name as prompted when saving the image                                        |
| postpr         | int                 |                                                                                     |
| postd1         | int                 |                                                                                     |
| mode           | int                 | Scan Mode                                                                           |
| currfac        | int                 | Current factor (either 1 or 5)                                                      |
| num_pointscans | int                 | Number of pointscans during image acquisition                                       |
| unitnr         | int                 |                                                                                     |
| version        | int                 |                                                                                     |
| gain           | int                 | Gain of PI                                                                          |
| img_data       | np.ndarray          | Data of the image as 2D numpy array, ordered according to scanning sequence (in nm) |
