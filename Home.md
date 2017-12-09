<launch>

  #### copy pasted from youtube video
  #### not used in video
  <node pkg="robot_localization" type="ekf_localization_node" name="ekf_se" clear_params="true">
    <rosparam command="load" file="$(find robot_localization)/params/ekf_template.yaml" /> 			#again with the yaml
  #### not used in video


  <param name="/use_sim_time" value="true"/>
  <node pkg="rviz" type="rviz" name="rviz"/>
  <node pkg="rosbag" type="play" name="rosbagplay" args="/Users/Pieter/Desktop/test1.bag --clock -d 2 -r 2" req....>
  <node name="ekf_odom" pkg="robot_localization" type="ekf_localization_node" clear_params="true">

    <param name="frequency" value="30"/>
    <param name="sensor_timeout" value="0.1"/>
    <param name="two_d_mode" value="false"/>

#coordinate frame specification
    <param name="map_frame" value="map"/>
    <param name="odom_frame" value="odom"/>				#"this is our odom instance"
    <param name="base_link_frame" value="base_link"/>
    <param name="world_frame" value="odom"/>

    <param name="transform_time_offset" value="0.0"/>

#input specification
    <param name="odom0" value="/husky_velocity_controller/odom"/>	#"we are fusing odometry from our husky and IMU"
    <param name="imu0" value="/imu/data"/>				#declared 'imu0' variable i guess?

#input configuration
    <rosparam param="odom0_config">					#"specification of what we're including"
	[false, false, false,
	false, false, false,
	true, true, true,						#? something something
	false, false, false,
	false, false, false]
    </rosparam>
    <rosparam param="imu0_config">
	[false,false,false,
	true,true,true,
	false,false,false
	true, true, false,
	true, true, true]
    </rosparam>

    <param name="odom0_differential" value="false"/>			#?????????? IDK WHAT THIS MEANS
    <param name="imu0°differential" value="false"/>

    <param name="odom0_relative" value="false"/>
    <param name="imu0_relative" value="false"/>

    <param name="imu0_remove_gravitational_acceleration" value="true"/>

    <param name="print_diagnostics" value="true"/>

    <param name="odom0_queue_size" value="10"/>
    <param name="imu0_queue_size" value="10"/>

    <param name="debug" value="false"/>
    <param name="debug_out_file value="debug_ekf_localization.txt"/>

    <rosparam param="process_noise_covariance">
	[0.1,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0, 0.1,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 
	   0,   0, 0.1,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,0.12,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,0.12,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,0.12,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0, 0.1,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0, 0.1,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0, 0.1,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,0.12,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,0.12,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,0.12,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.1,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.1,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.1]
    </rosparam>
    <rosparam param="initial_estimate_covariance">
	[0.01,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0, 0.01,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 
	   0,   0, 0.01,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,0.012,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,0.012,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,0.012,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0, 0.01,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0, 0.01,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0, 0.01,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,0.012,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,0.012,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,0.012,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.01,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.01,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.01]
    </rosparam>
  </node>



						#"here is the second instance" why is there a 2nd????
						# did i just rewrite the entire 'node' that was supposed to be in this fckg package?
  <node name="ekf_map" pkg="robot_localization" type="ekf_localization_node" clear_params="true">
    <param name="frequency" value="30"/>
    <param name="sensor_timeout" value="0.1"/>
    <param name="two_d_mode" value="false"/>
#coordinate frame specification
    <param name="map_frame" value="map"/>
    <param name="odom_frame" value="odom"/>				
    <param name="base_link_frame" value="base_link"/>
    <param name="world_frame" value="map"/>					# 'map' instead of 'odom' "which changes the result"

    <param name="transform_time_offset" value="0.0"/>
#input specification
    <param name="odom0" value="/husky_velocity_controller/odom"/>
    <param name="odom1" value="/odometry/gps"/>
    <param name="imu0" value="/imu/data"/>
#input configuration
    <rosparam param="odom0_config">	
	[false, false, false,
	false, false, false,
	true, true, true,
	false, false, false,
	false, false, false]
    </rosparam>
    <rosparam param="odom1_config">	
	[true,true,true,
	false, false, false,
	true, true, true,		
	false, false, false,
	false, false, false]
    </rosparam>
    <rosparam param="imu0_config">
	[false,false,false,
	true,true,true,
	false,false,false
	true, true, false,
	true, true, true]
    </rosparam>

    <param name="odom0_differential" value="false"/>
    <param name="odom1_differential" value="false"/>
    <param name="imu0°differential" value="false"/>

    <param name="odom0_relative" value="false"/>
    <param name="odom1_relative" value="false"/>
    <param name="imu0_relative" value="false"/>

    <param name="imu0_remove_gravitational_acceleration" value="true"/>

    <param name="print_diagnostics" value="true"/>

    <param name="odom0_queue_size" value="10"/>
    <param name="imu0_queue_size" value="10"/>

    <param name="debug" value="false"/>
    <param name="debug_out_file value="debug_ekf_localization.txt"/>

    <rosparam param="process_noise_covariance">
	[0.1,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0, 0.1,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 
	   0,   0, 0.1,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,0.12,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,0.12,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,0.12,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0, 0.1,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0, 0.1,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0, 0.1,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,0.12,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,0.12,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,0.12,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.1,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.1,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.1]
    </rosparam>
    <rosparam param="initial_estimate_covariance">
	[0.01,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0, 0.01,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 
	   0,   0, 0.01,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,0.012,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,0.012,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,0.012,   0,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0, 0.01,   0,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0, 0.01,   0,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0, 0.01,   0,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,0.012,   0,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,0.012,   0,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,0.012,   0,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.01,   0,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.01,   0,
	   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0, 0.01]
    </rosparam>

    <remap from="odometry/filtered" to="/odometry/filtered_map"/>
  </node>

  <node pkg="obot_localization" type="navsat_transform_node" name="navsat_transform" respawn="true" output="sc......"/>
    <param name="frequency" value="30"/>
    <param name="delay" value="3"/>
#"relevant settings"
    <param name="magnetic_declination_raians" value="0.25772695287784"/>	# hamburg: must change
    <param name="yaw_offset" value="0.25772695287784"/>				# "imu was offset so i had to add that in there"
    <param name="zero_altitude" value="true"/>					# false for here; now what?
    <param name="broadcast_utm_transform" value="true"/>			# utm? im not even using gps
    <param name="published_filtered_gps" value="true"/>				# "takes fused data and spits out gps data" don't fckg need
    <param name="use_odometry_yaw" value="false"/>
    <param name="wait_for_datum" value="false"/>
    <remap from="/odometry/filtered" to="/odometry/filtered_ap"/>
    <remap from="/gps/fix" to="/fix"/>
  </node

</launch>