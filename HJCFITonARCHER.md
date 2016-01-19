To get acquainted with ARCHER, we've performed a few tests with the current serial code.

###Some background information

####Filesystems
Once logged in ARCHER, there are two different filesystems we need to be aware of:

 * `/home`: This is the place were we land when logging in ARCHER. It is __only visible from the login nodes and the MOM nodes__ (the ones that can run `aprun` and send tasks to the compute nodes). You should use this space for storing job files (PBS files), outputs and the like.
 * `/work`: This is __visible from everywhere__: login, MOM and compute nodes. You should use this for storing executable files that'll be run by the compute nodes and other files that the compute nodes need to have access to when running those executables.

This way, if we submit a job that runs an executable file, that file __has to be__ in the `/work` filesystem, otherwise it won't be visible from the compute nodes and the job will fail.

Note we have a shared folder for RSDG and DCProgs team under `/work/ecse0506/ecse0506/shared` where we can place test data sets, etc.

####Environment

We have made a script that'll load all the necessary modules and put it in our `.bashrc` to run HJCFIT when logging in. You can see those [here](https://github.com/DCPROGS/HJCFIT/tree/develop/utils).

####Job files


#### Submitting a job


#### Queues





### Progress so far

#### Compile and test HJCFIT on the login and MOM nodes

#### Why the previous exercise won't work on computing nodes

#### How to run HJCFIT tests as jobs

 
