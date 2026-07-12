# VAD 실행 정리

## Environment

```text
conda env: vad
python: 3.8.20

gpu: NVIDIA RTX A5000
torch: 1.9.1+cu111
torchvision: 0.10.1+cu111
torchaudio: 0.9.1
torch cuda: 11.1
cudnn: 8005
nvcc: 11.1, V11.1.105

mmcv-full: 1.4.0
mmdet: 2.14.0
mmsegmentation: 0.14.1
mmdet3d: 0.17.1

nuscenes-devkit: 1.1.9
lyft-dataset-sdk: 0.0.8
plyfile: 1.0.3
pyquaternion: 0.9.9

numpy: 1.23.5
numba: 0.56.4
llvmlite: 0.39.1
networkx: 2.2
scikit-image: 0.19.3
opencv-python: 5.0.0.93
timm: 0.6.13
similaritymeasures: 1.4.0
tensorboard: 2.11.2
setuptools: 59.5.0
pip: 24.3.1
```

## Train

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

Stage 1은 `VAD_base_stage_1.py` 설정으로 perception 쪽을 먼저 학습한다.
주변 객체 detection, 주변 객체 미래 trajectory, map/vector 예측을 학습하고,
결과 checkpoint/log는 `work_dirs/vad_stage1`에 저장된다.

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

Stage 2는 Stage 1의 `latest.pth`를 이어 받아 ego vehicle planning을 학습한다.
즉 내 차의 미래 planning trajectory를 예측하는 부분까지 학습하는 단계다.

## Test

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

`tools/test.py`가 `VAD_base.pth` checkpoint를 불러와 validation set에서 inference/evaluation을 수행한다.
`VAD_base_stage_2_yax.py`는 `VAD_base.pth`에 맞는 old `img_norm_cfg`를 적용한 test용 config다.
예측 결과와 metric은 `work_dirs/VAD_base_eval/results_nusc.pkl`에 저장된다.

## Visualization

```bash
conda activate vad
cd ~/VAD

MPLBACKEND=Agg python tools/analysis_tools/visualization.py \
  --result-path work_dirs/VAD_base_eval/results_nusc.pkl \
  --save-path work_dirs/VAD_base_vis
```

`visualization.py`가 `results_nusc.pkl`을 읽어서 예측 객체, map, ego trajectory를 그린다.
`MPLBACKEND=Agg`는 화면을 띄우지 않고 서버/터미널 환경에서 바로 저장하기 위한 설정이다.
시각화 결과는 `work_dirs/VAD_base_vis`에 저장된다.
