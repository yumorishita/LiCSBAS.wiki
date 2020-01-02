# 4. Other Tools

For more details of the commands, use -h option to see the usage.

## LiCSBAS_flt2geotiff.py

```bash
LiCSBAS_flt2geotiff.py -i infile -p dempar [-o outfile] [--bigendian]
```

This script makes a **GeoTIFF** file from an image file (only in float format). The geotiff file can be read by a GIS software (e.g., [QGIS](https://qgis.org/en/site/)) and used to make a figure.

## LiCSBAS_cum2flt.py

```bash
LiCSBAS_cum2flt.py -d yyyymmdd [-i infile] [-o outfile] [-m yyyymmdd] [-r x1:x2/y1:y2] [--vstd] [--sin] [--mask maskfile] [--png]
```

This script outputs a float file of cumulative displacement from cum*.h5.

## LiCSBAS_cum2vel.py

```bash
LiCSBAS_cum2vel.py [-s yyyymmdd] [-e yyyymmdd] [-i infile] [-o outfile] [-r x1:x2/y1:y2] [--mask maskfile] [--png]
```

This script calculates velocity and its standard deviation from cum*.h5 and outputs them as a float file.

## LiCSBAS_cum2tstxt.py

```bash
LiCSBAS_cum2tstxt.py [-p x/y] [-g lon/lat] [-i cumfile] [-o tsfile] [-r x1:x2/y1:y2] [--mask maskfile]
```

This script outputs a txt file of time series of displacement at a specified point from cum*.h5.

## LiCSBAS_get_value_geo.py

```bash
LiCSBAS_get_value_geo.py -i infile -p dempar -l locfile [-o outfile] [--win_size 3] [--bigendian]
```

This script gets values from a float file at specified points in geographical coordinates. Average values of surrounding 9 pixels are also output.

## LiCSBAS_mask_flt.py

```bash
LiCSBAS_mask_flt.py -i infile -m maskfile [-o outfile]
```

This script masks a float file using a mask file.