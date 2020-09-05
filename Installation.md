# **Installation**

In the following, we describe how to install PROST on a Ubuntu system. Over the last few years, we had several Ubuntu versions installed and never encountered any problems with the installation routine, so we assume that it should work on any sufficiently recent version. At the moment, no other operating system is supported, but we are working on the integration of a patch that allows to run PROST on Windows (see issue #31 for more information). 

PROST is distributed in the hope that it will be useful to anyone, but without any warranty. The planner is not published under any license at the moment, but this is currently discussed in [issue #106](https://github.com/prost-planner/prost/issues/106).

We will install PROST in the directory prost-planner of our home directory and we assume that this is the working directory for the remainder of the installation. We assume the user is prost-user (and therefore the home directory is `/home/prost-user/`. Of course, you can replace ~/prost-planner with any other directory, but we assume for the rest of this installation guide that this is the folder where PROST is installed. As a first step, open a terminal and type:

```
cd ~ && mkdir prost-planner
```


***

### **Dependencies**
* Git
* g++
* cmake
* [BuDDy](http://sourceforge.net/projects/buddy/)
* Flex (2.6.4 or higher) / Bison (3.0.4)
* [Z3](https://github.com/Z3Prover/z3)

Except for Z3, dependencies are installed by the following command:

```
$ sudo apt install git g++ cmake bison flex libbdd-dev
```

***

Installation information for z3 can be found [here](https://github.com/Z3Prover/z3).
Without any guarantee for success, you can try the following steps to install z3:

 * `mkdir z3-binaries` (create z3 installation directory)
 * `git clone git@github.com:Z3Prover/z3.git z3` (clone z3 repo)
 * `cd z3` (switch to directory)
 * `./configure --prefix=/home/prost-user/z3-binaries` (configure and pass installation location)
 * `cd build && make` (build)
 * `make install` (install)

If BuDDy or z3 is not found automatically, you can set the environment variables
`$BDD_ROOT` and `Z3_ROOT`, which point to your BuDDY and z3 installation, resprectively.


### **Obtaining PROST**
The source code is made available in a public git repository. You can clone it to the directory prost-planner in your home folder with the following command:

```
$ git clone git@github.com:prost-planner/prost.git ~/prost-planner
$ cd ~/prost-planner
```
***

### **Compilation**

The planner consists of two parts, a parsing component which can be found in `~/prost-planner/src/rddl_parser`, and the search component in `~/prost-planner/src/search`. Both components are compiled in RELEASE mode in a single step by running the build script that can be found in the root folder of the planner (i.e., in ~/prost-planner/) with

```
$ ./build.py
```

and in DEBUG mode by running

```
$ ./build.py --debug
```

If you plan to perform experiments with PROST, please use the RELEASE mode.

***

### **Running PROST**

PROST is an online planner that interleaves planning and execution, so it requires interaction with a simulation environment. We use the server from the rddlsim project, which is maintained in a github repository at https://github.com/ssanner/rddlsim. To install rddlsim, follow the installation guide in the documentation of rddlsim that can be found in the repo. 

The simplest way to use rddlsim in combination with PROST is to set an environment variable RDDLSIM_ROOT that points to the rddlsim installation directory. If that directory is `~/rddlsim` (as we assume in the following), you can do so by opening the file `~/.bashrc` and adding the line `export RDDLSIM_ROOT=/home/<username>/rddlsim` at the end of the file, where <username> must be replaced with your Ubuntu username. Alternatively, you can simply execute the command

```
$ echo "export RDDLSIM_ROOT=/home/<username>/rddlsim" >> /home/<username>/.bashrc
```
(again, <username> must be replaced with your Ubuntu username).

This enables the usage of the run-server script from the testbed folder. For instance, to start the server on the elevators domain of IPC 2011 (all other RDDL domains that were used in an IPC can also be found in the `testbed/benchmarks` folder), execute

```
$ cd ~/prost-planner/testbed
$ ./run-server -b benchmarks/elevators-2011/

```
Note that the server has to keep running in order to be able to run the planner (i.e., once you started rddlsim via ./run-server, open another terminal to run PROST).

PROST consists of two components: a parser (in `src/rddl_parser`) and a search component (in `src/search`). Both are called sequentially with the prost.py script that can be found in the top level directory of the PROST repository

```
$ cd ~/prost-planner
$ ./prost.py [BUILD_MODE] INSTANCE_NAME CONFIG

```
where replacing the optional argument BUILD_MODE with "--debug" runs the planner in debug mode and INSTANCE_NAME is the name of an instance loaded with rddlsim (e.g., elevators_inst_mdp__1 for the first instance of the elevators domain of IPC 2011). If you use PROST this way, the parser will create an output file that is passed to the search component. At the end of the run, that output file is deleted. 

CONFIG is the configuration you want to use for the search component. To run the PROST planner in the version that was used at IPC 2011 (2014) and a seed of 1, replace CONFIG with `"[PROST -s 1 -se [IPC2011]]"` (`"[PROST -s 1 -se [IPC2014]]"`). For more information on search parameters of PROST and to see all search algorithms and heuristics that are implemented, run prost.py without any arguments.

To summarize, the following command runs the PROST version that was used at IPC 2014 on the first instance of the elevators domain seeded with 1:

```
$ ./prost.py elevators_inst_mdp__1 "[PROST -s 1 -se [IPC2014]]"

```

Note that there is also a README file in the repository. In case neither this description nor the README file are sufficient for your needs, please do not hesitate to contact us via email.