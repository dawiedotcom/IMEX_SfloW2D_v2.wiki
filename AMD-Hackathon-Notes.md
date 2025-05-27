# Notes for the EPCC/AMD Hackathon



## Build Instructions

Current instructions are as follows and might change soon:

### Modules
Load the AMD flang compiler:
```bash
$ module load amdflang-new/rocm-afar-6.1.0
$ which amdflang
> /opt/rocmplus-6.4.0/rocm-afar-6.1.0/bin/amdflang
```

### Enable CPU/GPU shared memory

```bash
export HSA_XNACK=1
```

### Get the code and generate the Makefile
```bash
$ git clone https://github.com/jklebes/IMEX_SfloW2D_v2 --branch=amd
$ cd IMEX_SfloW2D_v2
$ autoreconf
$ ./configure --prefix=$PWD
$ make FCFLAGS='-fopenmp' FC=amdflang LDFLAGS='' install
```

### Create a python venv

Some of the examples require Python packages for pre and post-processing:
```bash
$ python -m venv .venv
$ . .venv/bin/activate
(.venv) $ pip install numpy pandas netcdf4 matplotlib
```

### Run the Etna example
Same instructions as in [/EXAMPLES/EXAMPLE_ETNA/README.txt]:

```bash
(.venv) $ cd DEM
(.venv) $ unzip *.zip
(.venv) $ cd ..
(.venv) $ python create_input_ellipsoid.py
(.venv) $ ../../bin/IMEX_SfloW2D
> ...
> Time taken by iterations is 461.651952007 seconds                                                                    
> Elapsed real time =  483.532 seconds  
> ...
```



