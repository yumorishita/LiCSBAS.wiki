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
Otherwise you can use [Miniconda](https://docs.conda.io/en/latest/miniconda.html) (minimal installer for conda) and [LiCSBAS.yml](https://github.com/yumorishita/LiCSBAS/blob/master/LiCSBAS.yml) to install only the required modules. After installing Miniconda,

```bash
conda env create -f LiCSBAS.yml
conda activate licsbas
```

will create and activate an "licsbas" environment (see also [Managing environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file)). 

To install Anaconda or Miniconda, [pyenv](https://github.com/pyenv/pyenv) is one of the easiest ways.

## 1.2. LiCSBAS Module

```bash
cd <your_LiCSBAS_path>
git clone https://github.com/yumorishita/LiCSBAS.git
```

Then,

```bash
source <your_LiCSBAS_path>/LiCSBAS/bashrc_LiCSBAS.sh
```
You may add the line above to your ~/.bashrc.