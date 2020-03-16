# 1. Installation

## 1.1. Python3 and Required Modules

LiCSBAS needs following modules in Python3.
- astropy
- beautifulsoup4
- matplotlib
- gdal
- h5py
- numpy
- requests
- statsmodels

One of the easiest ways to prepare the environment is installing **[Anaconda](https://www.anaconda.com/distribution/)**. Anaconda includes all required modules **except gdal**. After installing Anaconda, install gdal, e.g., by
```bash
conda install gdal
```
## 1.2. LiCSBAS Module

```bash
cd <your_LiCSBAS_path>
git clone https://github.com/yumorishita/LiCSBAS.git
```

Then,

```bash
source <your_LiCSBAS_path>/LiCSBAS/bashrc_LiCSBAS.sh
```
You can add the line above to your ~/.bashrc.

