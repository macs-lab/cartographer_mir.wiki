# How to use

#### 1) Install 
- Follow the install instruction in README. (I recommend creating a new workspace for Cartographer because the build command is different, This way you can still use catkin_make for other packages in the original workspace)
- Type source install_isolated/setup.bash in the Cartographer workspace every time before using the package. Or add source ~/Cartographer/catkin_ws/install_isolated/setup.bash in .bashrc file.

#### 2) Record bag file. (More info on http://wiki.ros.org/rosbag/Tutorials/Recording%20and%20playing%20back%20data)
- Launch mir driver: $ roslaunch mir_driver mir.launch
- Login into mir.com for manual control
- (cd into your bagfile folder): $ rosbag record -a
- Move robot around, try to cover as many area as possible
- Ctrl+C to stop and save the bag file

#### 3) Validate the bag file
- cd BAGFILE_FOLDER
- $ cartographer_rosbag_validate -bag_filename BAG_FILE_NAME

- Example of BAG_FILE_NAME e.g., 2020-11-23-17-19-41.bag 

#### 4) Generates map
- $ roslaunch cartographer_mir offline_mir_100_rviz.launch bag_filenames:=PATH TO BAG FILES

#### 5) If encounters "map_builder.lua" not found error
- Copy all the configuration files(map_builder.lua) from cartographer into the configuration_files folder for cartographer_ros and cartographer_mir
- Build again: $catkin_make_isolated --install --use-ninja


