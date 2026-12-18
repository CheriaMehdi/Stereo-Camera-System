# Stereo vision | From image pairs to a 3D point cloud

Two views of the same scene contain depth information. This notebook estimates relative camera pose from matched features, reconstructs a sparse point cloud and filters isolated points. The disparity map provides a complementary dense view of the scene.

[Open the notebook](main.ipynb) · [Inspect the exported point cloud](output_point_cloud.ply) · [Browse the processing modules](modules/)

| Correspondences | Disparity |
| --- | --- |
| ![Matched keypoints across the stereo pair](docs/images/match.PNG) | ![Disparity map of the same scene](docs/images/disparity-map.PNG) |

## Reproduce the workflow

Run from the repository root in a Python virtual environment with a graphical desktop for Open3D.

```bash
git clone https://github.com/CheriaMehdi/Stereo-Camera-System.git
cd Stereo-Camera-System
python -m pip install notebook opencv-python numpy matplotlib open3d
jupyter notebook main.ipynb
```

The notebook uses the chessboard views in [images/cal](images/cal/) and starts with [left image 4](images/left/4.jpg) and [right image 4](images/right/4.jpg). Keep the directory structure intact. Use a copy of the repository if you want to preserve the exported reconstruction.

## How to read the reconstruction

1. **Calibrate.** Estimate intrinsics and lens distortion from chessboard corners. When changing the target, update the inner corner count and square size.
2. **Match.** Extract SIFT features and inspect the correspondences before estimating the essential matrix and relative pose.
3. **Rectify and triangulate.** Rectification aligns epipolar lines. Triangulation recovers sparse 3D locations from the two views.
4. **Filter.** Compare the point cloud before and after outlier removal. Check small object features before increasing filtering strength.

Relative pose estimated from the essential matrix gives a translation direction. Absolute distances require a known baseline or another scale reference.

## Point cloud inspection

| Raw points | Ground removal | Filtered points |
| --- | --- | --- |
| ![Raw reconstruction](docs/images/sparse3d.PNG) | ![Ground removal](docs/images/ground-removal.PNG) | ![Filtered reconstruction](docs/images/filtered-sparse.PNG) |

For a related implementation, see the [shared stereo project](https://github.com/SomaiaElbaradey/Stereo-Camera-System).
