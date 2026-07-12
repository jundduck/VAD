## YAX VAD Reproducible Setup

This fork records the exact VAD environment and commands used on `junseok` so
the project can be reproduced on another machine. Large local artifacts are not
tracked in GitHub: nuScenes data, checkpoints, test outputs, and visualization
videos are ignored. The directories `data/`, `ckpts/`, `test/`, and `work_dirs/`
are kept with `.gitkeep` placeholders only.

### Current Working State

- Conda env: `vad`
- Python: `3.8.20`
- GPU used: NVIDIA RTX A5000
- Torch stack: `torch==1.9.1+cu111`, `torchvision==0.10.1+cu111`, `torchaudio==0.9.1`
- OpenMMLab stack: `mmcv-full==1.4.0`, `mmdet==2.14.0`, `mmdet3d==0.17.1`, `mmsegmentation==0.14.1`
- Dataset tooling: `nuscenes-devkit==1.1.9`, `lyft-dataset-sdk==0.0.8`, `plyfile==1.0.3`, `pyquaternion==0.9.9`
- Numeric/vision packages: `numpy==1.23.5`, `numba==0.56.4`, `llvmlite==0.39.1`, `networkx==2.2`, `scikit-image==0.19.3`, `opencv-python==5.0.0.93`
- CUDA compiler: `nvcc` at `/home/yax/miniconda3/envs/vad/bin/nvcc`, CUDA compilation tools `11.1`, `V11.1.105`
- System compiler: `/usr/bin/gcc` and `/usr/bin/g++`, Ubuntu `11.4.0`
- Conda compiler: `x86_64-conda-linux-gnu-gcc/g++`, conda-forge `9.5.0-19`
- Verified checks:
  - `torch.cuda.is_available() == True`
  - CUDA version from torch: `11.1`
  - cuDNN version: `8005`
  - `from mmdet3d.ops import RoIAwarePool3d` works
  - `from nuscenes.nuscenes import NuScenes` works

Dataset package details from `python -m pip show`:

```text
nuscenes-devkit==1.1.9
  Location: /home/yax/miniconda3/envs/vad/lib/python3.8/site-packages
  Requires: cachetools, descartes, fire, jupyter, matplotlib, numpy,
            opencv-python, Pillow, pycocotools, pyquaternion, scikit-learn,
            scipy, Shapely, tqdm
  Required-by: mmdet3d

lyft-dataset-sdk==0.0.8
  Location: /home/yax/miniconda3/envs/vad/lib/python3.8/site-packages
  Requires: black, cachetools, fire, flake8, matplotlib, numpy, opencv-python,
            pandas, Pillow, plotly, pyquaternion, pytest, scikit-learn,
            scipy, Shapely, tqdm
  Required-by: mmdet3d

plyfile==1.0.3
  Location: /home/yax/miniconda3/envs/vad/lib/python3.8/site-packages
  Requires: numpy
  Required-by: mmdet3d

pyquaternion==0.9.9
  Location: /home/yax/miniconda3/envs/vad/lib/python3.8/site-packages
  Requires: numpy
  Required-by: lyft-dataset-sdk, nuscenes-devkit
```

Compiler check from the working machine:

```text
===== NVCC =====
/home/yax/miniconda3/envs/vad/bin/nvcc
Cuda compilation tools, release 11.1, V11.1.105

===== SYSTEM GCC / G++ =====
/usr/bin/gcc  -> gcc (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0
/usr/bin/g++  -> g++ (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0

===== CONDA GCC / G++ =====
/home/yax/miniconda3/envs/vad/bin/x86_64-conda-linux-gnu-gcc
  -> x86_64-conda-linux-gnu-gcc (conda-forge gcc 9.5.0-19) 9.5.0
/home/yax/miniconda3/envs/vad/bin/x86_64-conda-linux-gnu-g++
  -> x86_64-conda-linux-gnu-g++ (conda-forge gcc 9.5.0-19) 9.5.0
```

`pip check` may still report that `mmdet3d 0.17.1` wants older
`numpy<1.20.0` and `numba==0.48.0`. This repo intentionally keeps the current
working versions because VAD test and visualization have already run
successfully with them.

### Recreate The Conda Environment

```bash
conda create -n vad python=3.8 -y
conda activate vad

python -m pip install --upgrade pip
python -m pip install setuptools==59.5.0 wheel

python -m pip install \
  torch==1.9.1+cu111 \
  torchvision==0.10.1+cu111 \
  torchaudio==0.9.1 \
  -f https://download.pytorch.org/whl/torch_stable.html

python -m pip install mmcv-full==1.4.0 \
  -f https://download.openmmlab.com/mmcv/dist/cu111/torch1.9.0/index.html

python -m pip install mmdet==2.14.0 mmsegmentation==0.14.1
python -m pip install nuscenes-devkit==1.1.9 lyft-dataset-sdk==0.0.8 plyfile==1.0.3
python -m pip install scikit-image==0.19.3 networkx==2.2
python -m pip install timm==0.6.13 similaritymeasures==1.4.0 tensorboard==2.11.2
```

Install `mmdet3d==0.17.1` from a local editable checkout:

```bash
cd ~
git clone https://github.com/open-mmlab/mmdetection3d.git
cd mmdetection3d
git checkout v0.17.1
python -m pip install -v -e .

python - <<'PY'
import torch, mmcv, mmdet, mmseg, mmdet3d
from mmdet3d.ops import RoIAwarePool3d
from nuscenes.nuscenes import NuScenes

print("torch", torch.__version__, "cuda", torch.version.cuda)
print("mmcv", mmcv.__version__)
print("mmdet", mmdet.__version__)
print("mmseg", mmseg.__version__)
print("mmdet3d", mmdet3d.__version__)
print("mmdet3d ops ok")
print("nuscenes ok")
PY
```

If ROS is installed on the machine, check whether `PYTHONPATH` contains
`/opt/ros/humble/...python3.10...`. VAD worked on the current machine despite
that path being present, but for a clean reproduction it is safer to run VAD in
a terminal where ROS setup scripts have not been sourced.

### Local Data And Checkpoints

This repository does not include nuScenes, generated results, videos, or model
weights. Recreate the local layout manually:

```bash
cd ~/VAD
mkdir -p ckpts test work_dirs

# Option A: keep data directly inside the repo.
mkdir -p data/nuscenes data/can_bus

# Option B: current machine layout, where repo/data points to /data/VAD_data.
# Only run this when data/ is still the empty placeholder directory from Git.
rm -f data/.gitkeep
rmdir data
ln -s /data/VAD_data data
```

Expected nuScenes layout:

```text
data/
├── can_bus/
└── nuscenes/
    ├── maps/
    ├── samples/
    ├── sweeps/
    ├── v1.0-trainval/
    ├── vad_nuscenes_infos_temporal_train.pkl
    └── vad_nuscenes_infos_temporal_val.pkl
```

Download/copy these checkpoints locally when needed:

```text
ckpts/
├── VAD_base.pth
└── resnet50-19c8e357.pth
```

### Train

Training from scratch is possible but slow on a single A5000. A previous run
estimated roughly 26 days for Stage 1 with batch size 1, so training was not
continued locally.

Stage 1 learns perception, object future trajectory prediction, and map/vector
prediction:

```bash
conda activate vad
cd ~/VAD

python tools/train.py \
  projects/configs/VAD/VAD_base_stage_1.py \
  --launcher none \
  --deterministic \
  --work-dir work_dirs/vad_stage1 \
  --cfg-options data.samples_per_gpu=1 optimizer.lr=2.5e-5
```

Stage 2 loads Stage 1 and trains ego planning:

```bash
conda activate vad
cd ~/VAD

python tools/train.py \
  projects/configs/VAD/VAD_base_stage_2.py \
  --launcher none \
  --deterministic \
  --work-dir work_dirs/vad_stage2 \
  --cfg-options \
  load_from=work_dirs/vad_stage1/latest.pth \
  data.samples_per_gpu=1 \
  optimizer.lr=2.5e-5
```

### Test / Eval

Use `projects/configs/VAD/VAD_base_stage_2_yax.py` for the released
`VAD_base.pth`. The original released checkpoint was trained with the old image
normalization:

```python
img_norm_cfg = dict(
    mean=[103.530, 116.280, 123.675],
    std=[1.0, 1.0, 1.0],
    to_rgb=False)
```

Using the newer config normalization made planning, detection, and map metrics
look wrong. The `_yax` config only changes `img_norm_cfg` to match the released
checkpoint.

```bash
conda activate vad
cd ~/VAD

python tools/test.py \
  projects/configs/VAD/VAD_base_stage_2_yax.py \
  ckpts/VAD_base.pth \
  --launcher none \
  --eval bbox \
  --out work_dirs/VAD_base_eval/results_nusc.pkl
```

Expected output structure:

```text
work_dirs/VAD_base_eval/results_nusc.pkl
type: list
len: 6019
first item keys: pts_bbox, metric_results
pts_bbox keys:
  boxes_3d, scores_3d, labels_3d, trajs_3d,
  map_boxes_3d, map_scores_3d, map_labels_3d, map_pts_3d,
  ego_fut_preds, ego_fut_cmd
```

The local successful test used about 3.7 GB of 24.5 GB VRAM with batch size 1.
GPU utilization was around 73 percent during inference.

### Visualization

Visualization loads validation samples, VAD predicted objects/maps/ego
trajectory, and writes a video. On the current A5000 machine, visualizing all
6019 validation samples took about 4 hours.

```bash
conda activate vad
cd ~/VAD

MPLBACKEND=Agg python tools/analysis_tools/visualization.py \
  --result-path test/VAD_base_stage_2_yax/Sun_Jul_12_03_15_03_2026/pts_bbox/results_nusc.pkl \
  --save-path work_dirs/VAD_base_vis_yax
```

If the generated video has codec/player issues, convert it:

```bash
cd ~/VAD/work_dirs/VAD_base_vis_yax

ffmpeg -y -i vis.mp4 \
  -vf "scale=1920:-2" \
  -c:v libx264 \
  -pix_fmt yuv420p \
  -movflags +faststart \
  fixed_vis_1920.mp4
```

A local visualization-only patch was applied to
`projects/mmdet3d_plugin/core/bbox/structures/nuscenes_box.py` to handle future
trajectory shape mismatches while rendering. It does not affect training or
evaluation metrics.

### E2E Driving Challenge Notes

The 2026 Autonomous Driving AI Challenge E2E Driving task is close to VAD's
core use case:

```text
6 camera images
-> understand surrounding objects and lane/vector map structure
-> predict future ego vehicle trajectory
```

Challenge labels are expected to cover:

- Perception: Vehicle, Pedestrian, Cyclist/Biker 3D boxes
- Perception: surrounding agent future trajectories
- Perception: lane/map geometry
- Planning: ego past/future trajectory

When challenge data is released, do not only change the nuScenes path. The
dataset format is different and needs a converter or dataset adapter:

```text
challenge JPEG/parquet data
-> VAD-compatible temporal info pkl
-> VAD train/test
-> challenge-specific ego trajectory submission file
```

Use scenario-level train/val splitting, not random frame splitting, to avoid
temporal leakage.

## VAD v1 & v2

[project page](https://hgao-cv.github.io/VADv2/)

https://user-images.githubusercontent.com/45144254/229673708-648e8da5-4c70-4346-9da2-423447d1ecde.mp4

https://github.com/hustvl/VAD/assets/45144254/153b9bf0-5159-46b5-9fab-573baf5c6159


> [**VAD: Vectorized Scene Representation for Efficient Autonomous Driving**](https://arxiv.org/abs/2303.12077)
>
> [Bo Jiang](https://github.com/rb93dett)<sup>1</sup>\*, [Shaoyu Chen](https://scholar.google.com/citations?user=PIeNN2gAAAAJ&hl=en&oi=sra)<sup>1</sup>\*, Qing Xu<sup>2</sup>, [Bencheng Liao](https://github.com/LegendBC)<sup>1</sup>, Jiajie Chen<sup>2</sup>, [Helong Zhou](https://scholar.google.com/citations?user=wkhOMMwAAAAJ&hl=en&oi=ao)<sup>2</sup>, [Qian Zhang](https://scholar.google.com/citations?user=pCY-bikAAAAJ&hl=zh-CN)<sup>2</sup>, [Wenyu Liu](http://eic.hust.edu.cn/professor/liuwenyu/)<sup>1</sup>, [Chang Huang](https://scholar.google.com/citations?user=IyyEKyIAAAAJ&hl=zh-CN)<sup>2</sup>, [Xinggang Wang](https://xwcv.github.io/)<sup>1,&#8224;</sup>
> 
> <sup>1</sup> Huazhong University of Science and Technology, <sup>2</sup> Horizon Robotics
>
> \*: equal contribution, <sup>&#8224;</sup>: corresponding author.
>
>[arXiv Paper](https://arxiv.org/abs/2303.12077), ICCV 2023

## News
* **`31 Jan, 2026`:** VADv2 is accepted by ICLR 2026 🎉 !
* **`28 Sep, 2025`:** [RAD](https://hgao-cv.github.io/RAD) is accepted by NeurIPS 2025. Core code for RL training is released at [RAD](https://github.com/hustvl/RAD).
* **`27 Feb, 2025`:** Check out our latest work, [DiffusionDrive](https://github.com/hustvl/DiffusionDrive), accepted by CVPR 2025! This study explores multi-modal end-to-end driving using diffusion models for real-time and real-world applications.
* **`19 Feb, 2025`:** Checkout our new work [RAD](https://hgao-cv.github.io/RAD) 🥰, end-to-end autonomous driving with large-scale 3DGS-based Reinforcement Learning post-training.
* **`30 Oct, 2024`:** Checkout our new work [Senna](https://github.com/hustvl/Senna) 🥰, which combines VAD/VADv2 with large vision-language models to achieve more accurate, robust, and generalizable autonomous driving planning.
* **`20 Sep, 2024`:** Core code of VADv2 (config and model) is available in the `VADv2` folder. Easy to integrade it into the VADv1 framework for training and inference.
* **`17 June, 2024`:** CARLA implementation of VADv1 is available on [Bench2Drive](https://github.com/Thinklab-SJTU/Bench2Drive?tab=readme-ov-file).
* **`20 Feb, 2024`:** VADv2 is available on arXiv    [paper](https://arxiv.org/pdf/2402.13243)    [project page](https://hgao-cv.github.io/VADv2/).
* **`1 Aug, 2023`:** Code & models are released!
* **`14 July, 2023`:** VAD is accepted by ICCV 2023🎉! Code and models will be open source soon!
* **`21 Mar, 2023`:** We release the VAD paper on [arXiv](https://arxiv.org/abs/2303.12077). Code/Models are coming soon. Please stay tuned! ☕️

## Introduction
> VAD is a vectorized paradigm for end-to-end autonomous driving.

<div align="center">
<img src="./assets/arch.png" />
</div>

- We propose VAD, an end-to-end unified vectorized paradigm for autonomous driving. VAD models the driving scene as a fully vectorized representation, getting rid of computationally intensive dense rasterized representation and hand-designed post-processing steps.
- VAD implicitly and explicitly utilizes the vectorized scene information to improve planning safety, via query interaction and vectorized planning constraints.
- VAD achieves SOTA end-to-end planning performance, outperforming previous methods by a large margin. Not only that, because of the vectorized scene representation and our concise model design, VAD greatly improves the inference speed, which is critical for the real-world deployment of an autonomous driving system.

## Models

| Method | Backbone | avg. L2 | avg. Col. | FPS | Config | Download |
| :---: | :---: | :---: | :---: |  :---: | :---: | :---: |
| VAD-Tiny | R50 | 0.78 | 0.38 | 16.8 | [config](projects/configs/VAD/VAD_tiny_stage_2.py) | [model](https://drive.google.com/file/d/1KgCC_wFqPH0CQqdr6Pp2smBX5ARPaqne/view?usp=sharing) |
| VAD-Base | R50 | 0.72 | 0.22 | 4.5 | [config](projects/configs/VAD/VAD_base_stage_2.py) | [model](https://drive.google.com/file/d/1FLX-4LVm4z-RskghFbxGuYlcYOQmV5bS/view?usp=sharing) |

## Results
- Open-loop planning results on [nuScenes](https://github.com/nutonomy/nuscenes-devkit). See the [paper](https://arxiv.org/abs/2303.12077) for more details.

| Method | L2 (m) 1s | L2 (m) 2s | L2 (m) 3s | Col. (%) 1s | Col. (%) 2s | Col. (%) 3s | FPS |
| :---: | :---: | :---: | :---: | :---:| :---: | :---: | :---: |
| ST-P3 | 1.33 | 2.11 | 2.90 | 0.23 | 0.62 | 1.27 | 1.6 |
| UniAD | 0.48 | 0.96 | 1.65 | **0.05** | 0.17 | 0.71 | 1.8 |
| VAD-Tiny | 0.46 | 0.76 | 1.12 | 0.21 | 0.35 | 0.58 | **16.8** |
| VAD-Base | **0.41** | **0.70** | **1.05** | **0.07** | **0.17** | **0.41** | 4.5 |

- Closed-loop simulation results on [CARLA](https://github.com/carla-simulator/carla).

| Method | Town05 Short DS | Town05 Short RC | Town05 Long DS | Town05 Long RC |
| :---: | :---: | :---: | :---: | :---:|
| CILRS | 7.47 | 13.40 | 3.68 | 7.19 |
| LBC | 30.97 | 55.01 | 7.05 | 32.09 |
| Transfuser\* | 54.52 | 78.41 | 33.15 | 56.36 |
| ST-P3 | 55.14 | 86.74 | 11.45 | 83.15 |
| VAD-Base | **64.29** | **87.26** | **30.31** | 75.20 |

> \*: LiDAR-based method.

## Getting Started
- [Installation](docs/install.md)
- [Prepare Dataset](docs/prepare_dataset.md)
- [Train and Eval](docs/train_eval.md)
- [Visualization](docs/visualization.md)

## Catalog
- [x] Code & Checkpoints Release
- [x] Initialization

## Contact
If you have any questions or suggestions about this repo, please feel free to contact us (bjiang@hust.edu.cn, outsidercsy@gmail.com).

## Citation
If you find VAD useful in your research or applications, please consider giving us a star &#127775; and citing it by the following BibTeX entry.

```BibTeX
@article{jiang2023vad,
  title={VAD: Vectorized Scene Representation for Efficient Autonomous Driving},
  author={Jiang, Bo and Chen, Shaoyu and Xu, Qing and Liao, Bencheng and Chen, Jiajie and Zhou, Helong and Zhang, Qian and Liu, Wenyu and Huang, Chang and Wang, Xinggang},
  journal={ICCV},
  year={2023}
}

@article{chen2024vadv2,
  title={Vadv2: End-to-end vectorized autonomous driving via probabilistic planning},
  author={Chen, Shaoyu and Jiang, Bo and Gao, Hao and Liao, Bencheng and Xu, Qing and Zhang, Qian and Huang, Chang and Liu, Wenyu and Wang, Xinggang},
  journal={arXiv preprint arXiv:2402.13243},
  year={2024}
}
```

## License
All code in this repository is under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Acknowledgement
VAD is based on the following projects: [mmdet3d](https://github.com/open-mmlab/mmdetection3d), [detr3d](https://github.com/WangYueFt/detr3d), [BEVFormer](https://github.com/fundamentalvision/BEVFormer) and [MapTR](https://github.com/hustvl/MapTR). Many thanks for their excellent contributions to the community.
