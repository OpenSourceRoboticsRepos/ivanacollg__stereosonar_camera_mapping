# CLAUDE.md

Code of "Towards Versatile Opti-Acoustic Sensor Fusion and Volumetric Mapping for Safe Underwater Navigation" (ICRA 2026).
Two orthogonal imaging sonars, a camera and odometry are fused into a cloud with a confidence per point, which feeds a
Gaussian-process OctoMap. ROS 1 Noetic, catkin. A `ROS2` branch exists and is not covered here.

## Packages
- `stereosonar_camera_merge` (Python, plus a pybind11 CFAR module). `scripts/stereo_merge_node.py` synchronises the topics and
  takes a key frame every 5 cm or 10 degrees; `stereo_merge.py` segments with YOLO11n-seg, matches the sonars
  (`stereosonarRGB.py`) and expands them over the image. The 4th column of the cloud is a noise variance, `1/conf`.
- `gpcoctomap` (C++): `gpcoctomap_server` puts that variance on the diagonal of the GP covariance (`gpcregressor.h`).
- `sonar_oculus`: the Oculus sonar messages.

Launch: `roslaunch stereosonar_camera_merge merge.launch environment:=tank_disks|marina rviz:=false`, then `rosbag play X.bag --clock`.
Parameters are in `*/config/*_{tank_disks,marina}.yaml`. The weights go in `stereosonar_camera_merge/models/`.

## Things to know
- The mapper inserts a cloud only after 0.1 m or 0.2 rad of motion, more than the 5 cm / 10 degrees of the fusion node.
- `gpcoctomap_server` writes its PCD to the fixed path `/home/ivana-rfal/gpcoctomap.pcd` on exit.
- Its timer uses ROS time, so with `/use_sim_time` it measures bag time, not computing time.
- The `noise` parameter in the GP yaml is not used; the noise comes from the cloud.

## Docker
- `Dockerfile`: CPU only. The default command, `docker/demo/run_synthetic.sh`, works offline and checks the mapper and the CFAR module.
- `docker/fetch_data.sh <data>`: the authors' bags and weights (206 MB).
- `docker/demo/run_tank.sh`: both tank runs and every criterion (`check_tank.py`).
- `docker/demo/run_real.sh <environment> <bag> <gpc|gp> [name]`: complete pipeline; raw results in `$OUT/<name>` (`RATE` sets the playback rate).
- `docker/demo/evaluate_disk.py`: voxels against a fitted disk-plus-pole model, a stand-in for the CAD model, which is not released.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/ivanacollg__stereosonar_camera_mapping:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/ivanacollg__stereosonar_camera_mapping:demo osrr/ivanacollg__stereosonar_camera_mapping:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
