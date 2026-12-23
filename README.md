# ROS 2 depth-camera obstacle detection

Simulated RGB-D input (labeled everywhere; no real depth camera).
Pipeline: depth back-projection, voxel downsample, RANSAC ground plane,
height gate, connected-components obstacle clustering. Publishes
`PointCloud2` and a detections topic.

Measured: 5/5 obstacles in each of 60 frames at 5 Hz; estimated
ground-plane height 1.199-1.200 m against 1.200 m simulation truth,
under an idealized noise model.

Video: https://cnpcshangbo.github.io/assets/research/ros2-practice/depth_camera_demo.mp4

## Run

`bash run_ros2_docker.sh` runs the publisher/listener nodes in the
`ros:jazzy-ros-base` Docker image. Pipeline code is in `src/`
(pure numpy).

## Honest label

ROS 2 practice project built in December 2026 (started 2026-12-22) in
Docker with simulated/synthetic input. No physical robot or real sensor
was used, and this is not prior work experience. Built with AI
coding-agent assistance; reviewed by Bo Shang.

Write-up (all five systems): https://cnpcshangbo.github.io/posts/2026/12/ros2-practice-five-systems/
Index of the five repos: https://github.com/cnpcshangbo/ros2-practice
