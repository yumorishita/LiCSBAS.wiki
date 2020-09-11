# 2. Running LiCSBAS & Quick Start

## Quick Start

Make a working directory with the [frame ID of interest](https://github.com/yumorishita/LiCSBAS/wiki/2_1_Identify_frame) and move, e.g.,

```bash
mkdir 124D_04854_171313
cd 124D_04854_171313
```

Copy the batch script:

```bash
copy_batch_LiCSBAS.sh
```

then edit the copied `batch_LiCSBAS.sh` , e.g., for Campi Flegrei from September 2016 to May 2018:

```
---Line33---
do05op_clip="y"       # y/n
---Line38---
p05_clip_range_geo="14.03/14.22/40.78/40.90"  # e.g. 130.11/131.12/34.34/34.6 (in deg)
---Line60-61---
p01_start_date="20160909"     # default: 20141001
p01_end_date="20180508"       # default: today
------
```

Run the batch script:

```bash
./batch_LiCSBAS.sh
```

then all steps from 0-1 (downloading GeoTIFF files) to 1-6 (time series analysis) will run, and `GEOC`, `GEOCml1`, `GEOCml1clip`, `TS_GEOCml1clip` and `log` directories (~26 GB in total) will be created.

You can display the derived time series and velocity:

```bash
LiCSBAS_plot_ts.py -i TS_GEOCml1clip/cum_filt.h5 &
```

<img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS/images/sample_vel.png"  height="250"><img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS/images/sample_ts.png"  height="250"> 

To improve the result, edit parameters in `batch_LiCSBAS.sh` and re-run it.

## Workflow

<img src="https://raw.githubusercontent.com/wiki/yumorishita/LiCSBAS/images/workflow.png"  width="500">

Details can be found in the following pages.

1. [Identify Frame ID](https://github.com/yumorishita/LiCSBAS/wiki/2_1_Identify_frame)
2. [Steps 0-1 to 0-5: Prepare Stack of UNW Data](https://github.com/yumorishita/LiCSBAS/wiki/2_2_step01_5)
3. [Steps 1-1 to 1-6: Time Series Processing](https://github.com/yumorishita/LiCSBAS/wiki/2_3_step11_16)
4. [Batch Processing](https://github.com/yumorishita/LiCSBAS/wiki/2_4_batch_proc)
5. [For COMET Users](https://github.com/yumorishita/LiCSBAS/wiki/2_5_comet)

