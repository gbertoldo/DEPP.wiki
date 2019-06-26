Here we explain how to install DEPP on Linux Mint 19.1. So, let's go!

1. Open a terminal and install the Fortran 2008 compiler and MPI:

`sudo apt-get install gfortran`

`sudo apt-get install libopenmpi-dev openmpi-bin openmpi-doc`

2. [Download](https://github.com/gbertoldo/DEPP) DEPP

3. Move the downloaded file to a folder of your preference. Here, we copied it from ~/Downloads to ~/Documents.

`mv ~/Downloads?? ~/Documents`

4. Extract DEPP

5. Open a terminal and make the scripts executable:

`cd ~/Documents/??`

`chmod u+x ./depp_src/compile.sh ./compile.sh ./run.sh ./interface/C++/compile.sh ./interface/Fortran2008/compile.sh ./interface/Functions/compile.sh`

Thats it! Now, let's see some worked examples...
