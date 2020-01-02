# 3. Visualisation Tools

For more details of the commands, use -h option to see the usage.

## LiCSBAS_disp_img.py

```bash
LiCSBAS_disp_img.py -i image_file -p par_file [-c SCM5.roma_r] [--cmin None] [--cmax None] [--auto_crange 99] [--cycle 3] [--bigendian] [--png pngname] [--kmz kmzname]
```

This script displays an image file (only in float format).

<img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS/images/disp_img_insar.png"  width="300">  <img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS/images/disp_img_roma.png"  width="300"> 

## LiCSBAS_plot_ts.py

```bash
LiCSBAS_plot_ts.py [-i cum[_filt].h5] [--i2 cum*.h5] [-d results_dir] [-m yyyymmdd] [-r x1:x2/y1:y2] [--nomask] [--cmap cmap] [--vmin vmin] [--vmax vmax] [--auto_crange auto_crange] [--dmin dmin] [--dmax dmax] [--ylen ylen]
```

This script displays the velocity, cumulative displacement, and noise indices, and plots the time series of displacement. You can interactively change the displayed image/area and select a point for the time series plot. The reference area can also be changed by right dragging.

<img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS/images/sample_vel.png"  height="250"> <img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS/images/sample_ts.png"  height="250">

## LiCSBAS_profile.py

```bash
LiCSBAS_profile.py -i infile -p dempar [-r x1,y1/x2,y2] [-g lon1,lat1/lon2,lat2] [-o outfile] [--bigendian] [--nodisplay]
```

This script gets a profile data between two points specified in geographical coordinates or xy coordinates from a float file. A quick look image is displayed and a text file and kml file are output. 

<img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS/images/profile.png"  height="250">