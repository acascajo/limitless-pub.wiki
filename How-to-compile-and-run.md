## Known dependencies

* CMake 
* Gcc to compile C++20
* Hiredis: C interface to send data to Redis DB.
* Curl: to send data to InfluxDB or ElasticSearch
* InfluxDB is supported and embedded in the monitoring daemons.
* For GPU monitoring, CUDA is required. 
* IBA Libverbs for Infiniband support. 

### Databases

* InfluxDB2
* Redis

If none of the databases are running in the system (or the configuration does not specify the correct URI) the monitoring daemons will show error messages. Still, they will not fail and will continue executing.


## Compilation

The following steps assume a typical installation of the dependencies in the system. Please modify the CMakeLists.txt for custom installations to adapt the build instructions to your requirements.

1. Go to the root folder. 
2. Create a folder "build" and go inside --> mkdir build && cd build
3. Build the project --> cmake ..
4. Make the targets --> make -j4

### Optional flags to build the project: 

* If you want to use the Redis connector embedded, you should specify the -DENABLE_REDIS=ON during the CMake build process
>
> cmake -DENABLE_REDIS=ON ..
>

* If you want to use the InlfuxDB2 connector embedded, you should specify the -DENABLE_INFLUX=ON during the CMake build process
>
> cmake -DENABLE_INFLUX=ON ..
>

* If you want to use the GPU monitoring feature, CUDA is required, and you should specify the -DENABLE_GPU=ON during the CMake build process
>
> cmake -DENABLE_GPU=ON ..
>

* If you want to use the IBA monitoring support, Libverbs is required, and you should specify the -DENABLE_IBA=ON during the CMake build process
>
> cmake -DENABLE_IBA=ON ..
>


### Optional flags to refine data collection:

* If you want to collect power and energy consumption (based on intel rapl) please compile with:
>
> cmake -DENABLE_POWERCOLLECTOR=ON ..
>

* If you want to collect I/O metrics (percentage of bandwidth used and percentage of writes from the total) please compile with:
>
> cmake -DENABLE_IOCOLLECTOR=ON ..
>

* If you want to collect network usage metrics (interface speed and bandwidth) please compile with:
>
> cmake -DENABLE_NETWORKCOLLECTOR=ON ..
>


These steps will build four elements: 
1. libgptbon.a: library with all the functionality. 
2. proc-sender: the monitoring daemon.
3. LDS: the main server or aggregator (LDS vs LDA, depending on the input parameters)
4. generic-sender: an example of how to send generic data through the hierarchy. 

Please, check the "daemon_monitor.cpp" source file. Depending on the specified configuration during the building process, some pieces of the code are required. For example, if you want to enable a feature like Infiniband support, you will need to include the correct header in your code (in this case "cliente_monitor_iba.hpp", otherwise "cliente_monitor.hpp"). Or if you want to use Redis, you should include "redisdb.hpp" header file.





## Executables parameters 

The monitoring tool uses a configuration file to pass the parameters to the monitoring daemon: "init.dae". It should be in the same directory as the LDM binary. It includes tags to identify the parameters and make them understandable. 


An example of this file can be found in the "conf" folder. 

> \# LDM Configuration file
>
> \# sample period
>
> 5000
>
> \# master port
>
> 5000
>
> \# num measurements per sample
>
> 1
>
> \# server IP
>
> 10.0.0.35
>
> \# Database IP
>
> 127.0.0.1
>
> \# Bitmap mode
>
> 0
>
> \# Threshold filter OFF/ON 
>
> 0
>
> \# Threshold filter value
>
> 70
>
> \# Interval to get processes info (deprecated)
>
> -1
>
> \# TMR mode OFF/ON
>
> 0
>
> \# LDS/LDA backup ip 1 - used in case of connection failure
>
> -1
>
> \# LDS/LDA backup ip 2 - used in case of connection failure
>
> -1
>
> \# Send all metrics ON/OFF (in OFF mode, only events with values greater than "threshold" are sent
>
> 0
>
> \# Thresholds for notifications events
>
> \# Memory
>
> 95
>
> \# CPU
>
> 50
>
> \# IO
>
> 50
>
> \# Network bandwidth
>
> 50
> 
> \# Enegry consumption
> 
> 50
>
> 
> \# [Optional, depending on the build configuration]
>
> \# CCTI configuration
>
> 
> \# 2

### Online reconfiguration

Also, it is possible to create a file "conf.dae" with the same parameters as "init.dae" to allow online reconfigurations. If you want to change something without stopping and restarting the monitor, you can edit the "conf.dae" and the application will reconfigure itself automatically. 


## Execution

### LDM

In order to execute the daemon monitor, you need to edit the "init.dae" configuration file with the desired parameters. Then, copy the file into the folder where you want to execute the monitor: 

> /* copy the configuration file to the execution folder */
> 
> cp conf/init.dae \<dest_path\>
>
> /* edit the configuration file */
>
> vim \<dest_path\>/init.dae
>
> /* change the directory to the execution folder */
>
> cd <dest_path> 
>
> /* Execute */
>
> ./proc_sender
>

The output of this component can be seen in the terminal. It includes the configuration and one line per monitoring sample with the collected values. As running the TBON is not mandatory, the user can store this information in a file by redirecting the output to a log file. This log can be post-processed easily because every value is separated by a space. 
>
> ./proc_sender > log_node.txt
>
> cat log_node.txt
>
> ...
>
> IP_Addr Mem(GB) MemUsage(%) NCPU Ncores CPUBusy(%) 
>
> 127.0.1.1 128 8.12 18 36 86.7
>
> ...
>
 


### LDS/LDA

To execute the server or the aggregators, just set the correct parameters: 

Server: 

> ./LDS -p \<port listener\>

Aggregator:

> ./LDS -p \<port listener\> -s \<dest IP\> -r \<dest port listener\> 


Note that, for the aggregators, you should specify two different port numbers, one is for the current process (-p) and the other defines the port of destination (-r).



### Deployment without LDS/LDA

As LIMITLESS stores the collected metrics in Redis and Influx, in some cases, the TBON is not required because these components effectively manage the data. These components are considered good processes for those who want to do in-transit and in-situ processing (more than storing information). 



