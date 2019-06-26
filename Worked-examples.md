The objective function is calculated externally to DEPP. The calculator is interfaced with DEPP in the _./interface/_ folder. This folder contains three examples: a calculator written in C++, another one written in Fortran 2008 and the last one (also in Fortran) with a test suit with 15 objective functions.

All input files are within _./input/_ folder. The purpouse of these files are as follows:

* input_file.txt: contains the file name of the main input file;
* parameters_main.txt: contains general parameters of DEPP;
* parameters_de.txt: contains parameters of Differential Evolution (DE);    
* parameters_rsm.txt: contains parameters of Response Surface Methodology (RSM);
* parameters_de_rsm.txt: contains parameters of DE-RSM hybridization.

All files contain comments about the meaning of the parameters and about the avaliable options.

After setting all parameters, users must run the _./run.sh_ script in the root of the folder structure. By default, four threads are used. This number may be may be changed by editting _./run.sh_ script.