# Stereo camera configurations

Select the scene and platform to get the camera files used for that mapping run. Image sizes in the table are width × height in pixels.

| Scene | Aerial camera (AIR) | Ground camera (GROUND) |
| --- | --- | --- |
| Warehouse, Container 1 (集装箱1) | [960 × 540](container1/AIR/) | [960 × 540](container1/GROUND/) |
| Parking Lot 2 (停车场2) | [1080 × 720](parking2/AIR/) | [1080 × 720](parking2/GROUND/) |
| Airport (机场) | [1280 × 960](airport/AIR/) | [1280 × 960](airport/GROUND/) |
| Villa (别墅) | [1280 × 720](villa/AIR/) | [1080 × 720](villa/GROUND/) |

Each folder contains three files.

| File | Contents |
| --- | --- |
| `MCS_parameter.csv` | Capture parameters for both cameras, including focal length, image-plane width, image resolution and camera offsets. The original column names and values are preserved in UTF-8. |
| `camchain.yaml` | Pinhole intrinsics, distortion coefficients, image resolution and the transform from camera 0 to camera 1. |
| `orb-stereo.yaml` | The ORB-SLAM3 stereo settings for this sequence, including the left and right projection matrices. |

The left images are in `rgb/0/` and the right images are in `rgb/1/`. Match them by frame index and read the timestamp in seconds from the second column of `attitude.csv`. Frame intervals can vary.

All eight stereo pairs have a 0.50 m baseline. The two YAML formats express the transform in opposite directions. In `camchain.yaml`, `cam1.T_cn_cnm1` maps coordinates from camera 0 to camera 1 (x translation −0.50 m). In `orb-stereo.yaml`, `Stereo.T_c1_c2` maps coordinates from camera 1 to camera 0 (x translation +0.50 m).
