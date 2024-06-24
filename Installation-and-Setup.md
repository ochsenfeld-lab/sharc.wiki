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

## Some Important Tests
Run after compilation in the same environment
```
source modified-sharc/bin/sharcvars.sh
module load /opt/sw/Modules/4.7.1/modulefiles/fermions/2024.05.06
mkdir TEST
cd TEST
$SHARC/tests.py
```
Especially relevant are the tests `11~13` (LVC_overlap, LVC_pysharc, LVC_pysharc_netcdf), these must pass (Different output length is OK), otherwise weird bugs will happen during the tutorial that are hard to find/fix.