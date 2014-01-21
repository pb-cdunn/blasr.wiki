##Question 1: 
What if Blasr failed to compile because of the hdf5 errors, such as:

    H5Cpp.h: No such file or directory

or 

    In function H5Z_init_interface':H5Z.c:(.text+0x257): undefined reference toSZ_encoder_enabled'

##Answer to question 1:

These errors usually due to the fact that hdf5 headers and library are not installed or not found. You may want to: 

* Download and compile hdf5 library

    Blasr supports hdf5 1.8.4, 1.8.11 and 1.8.12, which can be downloaded from [http://www.hdfgroup.org/downloads/index.html]. We recommend to install hdf5 from strach (i.e., source code), instead of using the shared library directly. Do:

        $ cd PATH_TO_YOUR_HDF5  # for example  $ cd /home/you/hdf5-1.8.12/
        $ ./configure && make

* Verify that hdf5 headers and libraries have been created successfully.

        $ cd PATH_TO_YOUR_HDF5
        $ ls hdf5/include # You will see a bunch of headers such as H5Cpp.h, H5File.h and etc.
        $ ls hdf5/lib # You will see libraries such as libhdf5.a, libhdf5.so and etc.

* Compile blasr without installing hdf5 to your system path.

    Edit common.mk under YOUR_PATH_TO_BLASR:

            HDF5INCLUDEDIR ?= PATH_TO_YOUR_HDF5/hdf5/include
            HDF5LIBDIR     ?= PATH_TO_YOUR_HDF5/hdf5/lib
        
    You should be able to compile blasr now. Alternative options which do not require editing common.mk are as follows.

* Alternative option: compile blasr with hdf5 installed to your system path.

    If you have write permission, you can either make install hdf5, e.g.,

             $ cd PATH_TO_YOUR_HFD5
             $ make install

    or copy hdf5/include and hdf5/lib to your system header path and lib path respectively, e.g.,

             $ cp -r hdf5/include YOUR_SYSTEM_HEADER_PATH
             $ cp -r hdf5/lib YOUR_SYSTEM_HEADER_PATH

* Alternative option: compile blasr without install hdf5 to your system path, and without editing common.mk.

    You can install hdf5 to any path that you want, e.g.,

             $ cd PATH_TO_YOUR_HDF5
             $ ./configure --prefix=/home/you/anypath/ && make && make install

    and then export the following paths. 

            export LIBRARY_PATH=$LIBRARY_PATH:/home/you/anypath/lib
            export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/you/anypath/lib
            export C_INCLUDE_PATH=$C_INCLUDE_PATH:/home/you/anypath/include
            export CPLUS_INCLUDE_PATH=$CPLUS_INCLUDE_PATH:/home/you/anypath/include
