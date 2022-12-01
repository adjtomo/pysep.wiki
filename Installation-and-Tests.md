## Installation 

We recommend installing PySEP into a Conda environment. Dependencies are 
installed via Conda where possible, with Pip used to install PySEP itself. 

>__NOTE__: We are currently working to get [PySEP hosted on PyPi and Conda.](https://github.com/adjtomo/pysep/issues/55) 

This will set two command line tools `pysep` and `recsec`
```bash
conda create -n pysep python=3.10
conda activate pysep
git clone https://github.com/uafgeotools/pysep.git
cd pysep
conda config --add channels conda-forge 
conda install --file requirements.txt
pip install -e .
```

## Running Tests

PySEP comes with unit testing which should be run before and after making any
changes to see if your changes have altered the expected code behavior.

```bash
cd pysep/tests
pytest

A successful run of the test suite should be met with the following log message