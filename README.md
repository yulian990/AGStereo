# AGStereo

AGStereo is a stereo vision dataset for studying how aerial and ground robots map the same scene from different viewpoints. It pairs aerial and ground stereo sequences with ground-truth trajectories from a warehouse, a parking lot, an airport, and a villa. Both platforms use a 0.50 m stereo baseline.

## Dataset download

**[Download AGStereo.zip from Baidu Netdisk (44.44 GB)](https://pan.baidu.com/s/1hdwGR5pR7BqryIEu6vhpKg?pwd=yl99)**

Extraction code (提取码) `yl99`

The [camera configuration table](configs/README.md) links to the stereo calibration and ORB-SLAM3 settings for each aerial and ground sequence used in the four mapping runs. Select the scene and platform before loading a configuration. In the Villa run, for example, the aerial images are 1280 × 720 and the ground images are 1080 × 720.

## Villa mapping demo

[![Accelerated preview of the Villa run. Separate aerial and ground maps merge into a single map while the two camera views and submap transfers remain visible.](media/villa-preview.gif)](media/villa-demo.mp4?raw=1)

**[Download the full demo (MP4, 1080p, 59 seconds)](media/villa-demo.mp4?raw=1)**

At **13.9 seconds** in the accelerated video, the aerial and ground maps merge for the first time. The right-hand panels show the two left-camera views. The lower panels identify each submap as it is sent and show when the server acknowledges it.

For this run, each robot uses its ground-truth trajectory as local odometry, expressed relative to its own starting pose. The mapping server estimates the transformation between the robots from their submaps.

## How PAGMap aligns the maps

Each robot integrates stereo depth into local truncated signed distance field (TSDF) submaps. The server tracks planes and region points across successive submaps and matches triplets of these geometric primitives between the aerial and ground maps. It checks candidate alignments against surfaces in multiple submaps, then refines the alignment and optimizes the submap poses to build a shared dense map.

## Manuscript

*PAGMap: Aerial–Ground Collaborative TSDF Mapping via Triplet Matching of Persistent Geometric Primitives*

Lian Yu, Dongsheng Li, Guoyan Wang, Qiming Qi, Fei Zhao, Yifeng Niu, and Hongqi Fan
