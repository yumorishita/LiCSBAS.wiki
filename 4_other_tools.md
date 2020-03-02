# 4. Other Tools

For more details of the commands, use -h option to see the usage.

## LiCSBAS_flt2geotiff.py

```bash
LiCSBAS_flt2geotiff.py -i infile -p dempar [-o outfile] [--zero2nan] [--nan2zero] [--a_nodata num] [--bigendian]

 -i  Path to input file (float, little endian)
 -p  Path to dem parameter file (EQA.dem_par)
 -o  Output geotiff file (Default: infile[.geo].tif)
 --a_nodata   Assign a specified nodata value in output (Default: nan)
              "None" assigns no value as nodata
 --zero2nan   Replace 0 with nan (Default: NOT replace 0 with nan)
 --nan2zero   Replace nan with 0 (Default: NOT replace nan with 0)
 --bigendian  If input file is in big endian
```

This script makes a GeoTIFF file from an image file (only in float32 format). The geotiff file can be read by a GIS software (e.g., QGIS) and used to make a figure. Nan will be regarded as NoDataValue as default. 0 can be replaced with nan.

## LiCSBAS_cum2flt.py

```bash
LiCSBAS_cum2flt.py -d yyyymmdd [-i infile] [-o outfile] [-m yyyymmdd] [-r x1:x2/y1:y2] [--mask maskfile] [--png]

 -d  Date to be output
 -i  Path to input cum file (Default: cum_filt.h5)
 -o  Output float32 file (Default: yyyymmdd_yyyymmdd.cum)
 -m  Master (reference) date (Default: first date)
 -r  Reference area (Default: same as info/*ref.txt)
     Note: x1/y1 range 0 to width-1, while x2/y2 range 1 to width
     0 for x2/y2 means all. (i.e., 0:0/0:0 means whole area).
 --mask  Path to mask file for ref phase calculation (Default: No mask)
 --png   Make png file (Default: Not make png)
```

This script outputs a float32 file of cumulative displacement from cum*.h5.

## LiCSBAS_cum2vel.py

```bash
LiCSBAS_cum2vel.py [-s yyyymmdd] [-e yyyymmdd] [-i infile] [-o outfile] [-r x1:x2/y1:y2] [--vstd] [--sin] [--mask maskfile] [--png]

 -s  Start date of period to calculate velocity (Default: first date)
 -e  End date of period to calculate velocity (Default: last date)
 -i  Path to input cum file (Default: cum_filt.h5)
 -o  Output vel file (Default: yyyymmdd_yyyymmdd.vel[.mskd])
 -r  Reference area (Default: same as info/*ref.txt)
     Note: x1/y1 range 0 to width-1, while x2/y2 range 1 to width
     0 for x2/y2 means all. (i.e., 0:0/0:0 means whole area).
 --vstd  Calculate vstd (Default: No)
 --sin   Add sin (annual) funcsion to linear model (Default: No)
         *.amp and *.dt (time difference wrt Jan 1) are output
 --mask  Path to mask file for ref phase calculation (Default: No mask)
 --png   Make png file (Default: Not make png)
```

This script calculates velocity and its standard deviation from cum\*.h5 and outputs them as a float32 file. Amplitude and time offset of the annual displacement can also be calculated by --sin option.

## LiCSBAS_cum2tstxt.py

```bash
LiCSBAS_cum2tstxt.py [-p x/y] [-g lon/lat] [-i cumfile] [-o tsfile] [-r x1:x2/y1:y2] [--mask maskfile]

 -p  x/y coordinate of a point to be output (index range 0 to width-1)
 -g  Lon/Lat of a point to be output
 -i  Input cum*.h5 file (Default: cum_filt.h5)
 -o  Output txt file of time series (Default: ts_[x]_[y].txt)
 -r  Reference area (Default: same as info/*ref.txt)
     Note: x1/y1 range 0 to width-1, while x2/y2 range 1 to width
     0 for x2/y2 means all. (i.e., 0:0/0:0 means whole area).
 --mask  Path to mask file for ref calculation (Default: No mask)

 Note: either -p or -g must be specified.
```

This script outputs a txt file of time series of displacement at a specified point from cum*.h5.

## LiCSBAS_get_value_geo.py

```bash
LiCSBAS_get_value_geo.py -i infile -p dempar -l locfile [-o outfile] [--win_size int] [--bigendian]

 -i  Input file (float, little endian, geocoded)
 -p  Dem parameter file (EQA.dem_par)
 -l  Text file of lists of point locations (lat lon)
 -o  Output text file (Default: [locfile]v.txt)
     Format: lat lon x y value value_avg (x/y start from 0)
 --win_size   Window size of boxcar averaging, must be odd integer (Default: 3)
 --bigendian  If input file is in big endian
```

This script gets values (and x/y coordinates) from a float32 file at specified points in geographical coordinates. Average values in a boxcar window are also output.

## LiCSBAS_mask_flt.py

```bash
LiCSBAS_mask_flt.py -i infile -m maskfile [-o outfile]

 -i  Path to input float file
 -m  Path to maskfile
 -o  Output masked float file (Default: infile.mskd)
```

This script masks a float32 file using a mask file.