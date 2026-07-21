### A.1 Compile and Install rs_driver

RS Driver provides a cross-platform LiDAR driver kernel for RoboSense LiDAR products, which is convenient for users to re-develop and use. The driver kernel of v1.5.10 and later versions already support analysis and transformation of E1 point cloud. Users can download the rs_driver package from our official account on GitHub : 

https://github.com/RoboSense-LiDAR/rs_driver 

rs_driver currently supports the following systems and compilers: 

1. Windows: 
    - MSVC (VS2017 & VS2019 tested) 
    - Mingw-w64 (x86_64-8.1.0-posix-seh-rt_v6-rev0 tested) 

2. Ubuntu (16.04, 18.04, 20.04): 
    - gcc (4.8+) 

#### A.1.1 Install Dependent Libraries

rs_driver depends on the following third-party libraries, which need to be installed before compilation: 

- Boost 
- Pcap 
- PCL (not required, can be ignored if visualization tools are not needed) 
- Eigen3 (not required, can be ignored if built-in coordinate transformation is not needed) 

Install the above dependent libraries in Ubuntu: 

```
sudo apt-get install libboost-dev libpcap-dev libpcl-dev libeigen3-dev
```

Install the above dependent libraries in Windows: 

- Boost 

    The Boost library needs to be compiled from source code under Windows, please refer to the [official guide](https://www.boost.org/doc/libs/1_67_0/more/getting_started/windows.html). After compiling and installing, add the path of Boost to the system environment variable `BOOST_ROOT`. 
    
    If you use MSVC, you can also choose to directly download the pre-compiled installation package of the corresponding version. 

    ![](../../assets/e1r/A-1.jpg){: .manual-img--xl }
    <p align="center" style="font-size: 0.9em; color: gray;">Add environment variables</p>

- pcap 

    First, install the [pcap runtime library](https://www.winpcap.org/install/bin/WinPcap_4_1_3.exe). Download the [developer package](https://www.winpcap.org/install/bin/WpdPack_4_1_2.zip) to any location. Then, add the path of `WpdPack_4_1_2/WpdPack` to the environment variable `PATH`.

- PCL (not required, can be ignored if visualization tools are not needed) 

    - MSVC 

        If you are going to use the MSVC compiler, please install the official installation package provided by PCL. Select "Add PCL to the system PATH for xxx" during installation: 

        ![](../../assets/e1r/A-2.jpg){: .manual-img--xl }
        <p align="center" style="font-size: 0.9em; color: gray;">PCL Set up</p>

    - Mingw-w64

        PCL does not provide the official mingw compilation library, users need to compile PCL from source code and install it according to the official tutorial. 

#### A.1.2 Use of rs_Driver

#### A.1.2.1 rs Driver Installation and Use

Take the Linux environment as an example for driver compilation (rs_driver currently does not support installation and use in windows system), execute the following codes to install the driver 

```bash
cd rs_driver
mkdir build && cd build
cmake .. && make -j4
sudo make install 
```

#### A.1.2.2 Use as a Submodule

When rs_driver is used as a submodule, the following commands need to be added to the `CMakeLists.txt` file. (add rs_driver as a submodule to the project, use the `find_package()` instruction to find rs_driver, and then link the relevant library).

```camke
add_subdirectory( $PROJECT_SOURCE_DIR$ /rs_driver)
find_package(rs_driver REQUIRED)
include_directories( $rs_driver_INCLUDE_DIRS$ )
target_link_libraries(project $rs_driver_LIBRARIES$ ) 
```

#### A.1.3 Demo Programs & Visualization Tools

#### A.1.3.1 Demo Programs

rs_driver provides two demo programs. Users can refer to the demo programs to write code, call interfaces and store them in `rs_driver/demo`: 

1. demo_online.cpp 
2. demo_pcap.cpp 

To compile the two demo programs, users can add the parameters when executing the CMake configuration. 

```bash
cmake -DCOMPILE_DEMOS=ON .. 
```

#### A.1.3.2 Visualization Tools

rs_driver provides a point cloud visualization tool based on PCL, which is stored in `rs_driver/tool`: 

1. rs_driver_viewer.cpp 

To compile the two demo programs, users can add the parameters when executing the CMake configuration:

```bash
cmake -DCOMPILE_TOOLS=ON .. 
```

#### A.1.4 Coordinate Transformation

rs_driver provides a built-in coordinate transformation feature, which can directly output the point cloud after coordinate transformation, which saves users the time-consuming extra operations of coordinate transformation on the point cloud. If you want to enable this feature, add the parameters when executing CMake configuration:

```bash
cmake -DENABLE_TRANSFORM=ON .. 
```

### A.2 Compile and Install rslidar_sdk

rslidar _sdk is the ROS-based driver SDK. You can download it from the RoboSense GitHub repository or contact RoboSense for access. 

1. rslidar_sdk depends on rs_driver, which is the basic RoboSense driver.

    [Download rs_driver](https://github.com/RoboSense-LiDAR/rs_driver)

2. If you are using ROS2, rslidar_sdk also depends on rslidar_msg, which defines the message format. 

    [Download rslidar_msg](https://github.com/RoboSense-LiDAR/rslidar_msg)

3. The SDK package contains comprehensive usage guidelines. Before using the driver SDK, please read the README file and documentation under the doc folder. 

    [Download SDK](https://github.com/RoboSense-LiDAR/rslidar_sdk)
