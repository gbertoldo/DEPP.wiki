Here we explain how to install DEPP on Linux Mint 19.1. So, let's go!

1. Open a terminal and install Fortran 2008 compiler and MPI (in this case, GNU Fortran >=7.4.0 and Open MPI >=2.1.1):

`sudo apt-get install gfortran`

`sudo apt-get install libopenmpi-dev openmpi-bin openmpi-doc`

For running examples, you will also need a C++ compiler (GNU C++ g++ >=7.4.0):

`sudo apt-get install g++`

2. [Download](https://github.com/gbertoldo/DEPP) DEPP

3. Move the downloaded file to a folder of your preference. Here, we copied it from ~/Downloads to ~/Documents.

`mv ~/Downloads/DEPP-master.zip ~/Documents/DEPP-master.zip`

4. Extract DEPP

`cd ~/Documents`

`unzip DEPP-master.zip`

5. Rename DEPP-master to DEPP:

`mv DEPP-master DEPP`

6. Enter into DEPP folder and make all scripts executable:

`cd ./DEPP`

`chmod u+x ./depp_src/compile.sh ./compile.sh ./run.sh ./interface/C++/compile.sh ./interface/Fortran2008/compile.sh ./interface/Functions/compile.sh`

7. Compile the source code

`./compile.sh`

8. Installation may be checked with the autoCheck.sh Bash script. Just enter 

`bash autoCheck.sh`

That's it! Now, let's see some [worked examples](https://github.com/gbertoldo/DEPP/wiki/Worked-examples)...
