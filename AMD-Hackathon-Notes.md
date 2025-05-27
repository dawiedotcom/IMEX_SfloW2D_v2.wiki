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
### Get the code and generate the Makefile
```bash
$ git clone https://github.com/jklebes/IMEX_SfloW2D_v2 --branch=lastworking
$ cd IMEX_SfloW2D_v2
$ autoreconf
$ ./configure --prefix=$PWD
$ make FCFLAGS='' FC=amdflang LDFLAGS='' install
```




