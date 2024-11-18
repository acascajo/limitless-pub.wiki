## Known dependencies

* CMake 
* Hiredis: C interface to send data to Redis DB.
* Curl: to send data to InfluxDB or ElasticSearch
* Gcc to compile C++20
* For GPU monitoring, CUDA is required. 
* InfluxDB is supported and embedded in the monitoring daemons.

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

Optional flags to build the project: 

todo: enable Redis, enable Influx, enable GPU, etc.


## Executables parameters 

The monitoring tool uses configuration files to pass the arguments to the different components. They include tags to identify the arguments and make them understandable. There are two configuration files: "init.dae" and "init.serv". The first one should be in the same directory as the LDM binary and the second one in the same directory as the LDA/LDS binary. 

todo: check if it checks the same file or another one. [They are automatically processed and re-processed every sampling interval (it allows reconfigurations in run time).]

Examples of these files can be found in the "conf" folder. 





