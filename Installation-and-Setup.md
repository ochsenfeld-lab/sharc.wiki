## Get all the code
```
git clone https://gitlab.lrz.de/rdv/modified-sharc.git
git clone https://github.com/marin-sapunar/cis_nto.git
cd modified-sharc
git checkout sharc_MartinPeschel
cd ..
```

## Setup the Environment
If you do not have conda quickly install micromamba.
```
"${SHELL}" <(curl -L micro.mamba.pm/install.sh)
source ~/.bashrc   #assuming you are using bash
```
Now we can set-up the environment. 
```
micromamba create -n shermions -c conda-forge python=3.9 numpy scipy h5py six matplotlib netcdf4 overrides pyfftw mdtraj pyscf geometric parmed ase
```

## Compile the Code on the Ochsenfeld Cluster
```
srun -p all -t 1-00:00:00 -J Compile -A $USER --exclusive --partition l --qos 1d --pty bash -i
source ~/.bashrc
micromamba activate shermions
unset MODULEPATH
source /opt/sw/Modules/4.7.1/init/bash
module load /opt/sw/Modules/4.7.1/modulefiles/icc/2023
module load /opt/sw/Modules/4.7.1/modulefiles/mkl/2023
cd modified-sharc/pysharc/
make install
cd ../source
make install
cd ../../cis_nto
mkdir build
cd build
cmake .. -DF95ROOT=/opt/sw/libraries/intel-oneapi/2023/build/mkl/latest
make
```

## Check sharcvars.sh
To run the test successfully, you might need to modify `sharcvars.sh`, such that everything is loaded correctly.
It should look something like this
```
export SHARC_BASE=/home/mpeschel/COOX_implementation/sharc
export SHARC=/home/mpeschel/COOX_implementation/sharc/bin
export PYSHARC=/home/mpeschel/COOX_implementation/sharc/pysharc
export SHARCLIB=/home/mpeschel/COOX_implementation/sharc/lib
export ANACONDA=/opt/sw/libraries/conda-venvs/3.11.7/latest/env
#source $ANACONDA/../../etc/profile.d/conda.sh
#conda activate $ANACONDA
export PYTHONPATH=$SHARCLIB:$PYSHARC:$PYTHONPATH
export LD_LIBRARY_PATH=$SHARCLIB:$ANACONDA/lib:$ANACONDA/../../lib:$LD_LIBRARY_PATH
export HOSTNAME=`hostname`
unset MODULEPATH
source /opt/sw/Modules/4.7.1/init/bash

module load /opt/sw/Modules/4.7.1/modulefiles/icc/2023
module load /opt/sw/Modules/4.7.1/modulefiles/mkl/2023
module load /opt/sw/Modules/4.7.1/modulefiles/fermions/2024.05.06

module load /opt/sw/Modules/4.7.1/modulefiles/conda-venvs/3.11.7-latest
#module load /opt/sw/Modules/4.7.1/modulefiles/sharc/peschel-20240613
module load /opt/sw/Modules/4.7.1/modulefiles/cis_nto/master-20240613

export LD_PRELOAD=/opt/sw/libraries/conda-venvs/3.11.7/latest/env/lib/python3.11/site-packages/scipy/fft/_pocketfft/../../../../../libstdc++.so.6
```

## Some Important Tests
Run after compilation in the same environment
```
source modified-sharc/bin/sharcvars.sh
module load /opt/sw/Modules/4.7.1/modulefiles/fermions/2024.05.06
mkdir TEST
cd TEST
$SHARC/tests.py
```
Especially relevant are the tests LVC_overlap, LVC_pysharc, and LVC_pysharc_netcdf. These must pass (Different output lengths are OK), otherwise, weird bugs will happen during the tutorial that are hard to find/fix. There is also a test for the FermiONs interface, FERMIONS_cis_nto, which should pass with small value deviations.