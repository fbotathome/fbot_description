# Robot versions and odometry calibration

`robot_version:=v1|v2` selects `config/robot/<version>.yaml`. That file is the only source of the
base geometry and is read by:

- `urdf/base/base.xacro` (wheel positions and sizes),
- `urdf/base/base_ros2_control.xacro` (driver serial port, max velocity),
- `fbot_bringup/launch/base.launch.py` (merges `wheel.radius` / `wheel.separation` into the
  diff-drive controller parameters).

So the model, the driver and odometry cannot disagree.

> `v2.yaml` is generated from the Onshape CAD (`tools/v2_from_onshape.py`, see `v2_from_onshape.md`).
> Values measured on the robot go in its `measured.wheel` section, which overrides the CAD values
> and survives re-running the tool. Current v2: radius **0.072** (measured; CAD said 0.0984),
> separation 0.344 (CAD, not calibrated yet).

## What the numbers do

- **wheel.radius**: commanded speed and odometry distance both scale with it. If the real radius
  is larger than configured, the robot drives faster than commanded and `/odom` under-reports
  distance by the same ratio.
- **wheel.separation**: odometry yaw scales with `1/separation`. Too small a value makes `/odom`
  over-report rotation.

The EKF (`config/ekf.yaml`) fuses only yaw *rates* (odometry vyaw + IMU vyaw), not absolute yaw, so a
wrong separation still shows up as heading drift. Nothing hides distance errors except AMCL.

## Calibration

With the robot on the floor and `ros2 launch fbot_bringup boris.launch.py` running:

1. **Distance.** Mark 2 m on the floor. Drive straight at 0.2 m/s
   (`ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}}"`) and stop at
   the mark. Read the distance from `/odom`.
   `radius_new = radius_old * real_distance / odom_distance`
2. **Rotation.** Spin in place (`angular.z: 0.3`) exactly 360 degrees (use a floor mark).
   `separation_new = separation_old * odom_yaw / real_yaw`
3. Write the values in `config/robot/<version>.yaml` (v1: `wheel:`; v2: `measured.wheel:`, since
   the rest of the file is generated), rebuild, repeat until the error is a few %.

Fine adjustments without touching the geometry: `wheel_separation_multiplier`,
`left_wheel_radius_multiplier`, `right_wheel_radius_multiplier` in `config/boris_controllers.yaml`.
