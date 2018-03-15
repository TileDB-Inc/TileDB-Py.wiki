To use a miniconda install of libtileb, you need to update the CPATH and LIBRARY_PATHS to link correctly when building from source or using a pip install of TileDB-Py.

Example Steps:
```
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh
bash ~/miniconda.sh -b -p $HOME/miniconda
export PATH="$HOME/miniconda/bin:$PATH"
conda update conda
conda create -n tiledb
conda activate tiledb
conda install -c conda-forge tiledb
export CPATH=$CONDA_PREFIX/include
export LIBRARY_PATH=$CONDA_PREFIX/lib
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib
```