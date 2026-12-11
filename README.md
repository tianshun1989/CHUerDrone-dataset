# CHUerDrone Dataset

**CHUerDrone** is a UAV-aerial vehicle detection dataset for intelligent traffic monitoring.
It was introduced in the paper *"面向智能交通监控的无人机航拍车辆目标检测优化"* (Optimization of
UAV-Aerial Vehicle Object Detection for Intelligent Traffic Monitoring), Beijing Jiaotong
University Journal.

**数据来源 / Dataset source**

长安大学田顺课题组（交通气象与行车安全技术课题组）

Tian Shun Research Group (Transportation Meteorology and Driving Safety Technology Research Group), Chang’an University

**联系方式 / Contact**

E-mail:tianshun@chd.edu.cn

<p align="center">
  <img src="preview/grid_preview.jpg" alt="CHUerDrone sample images" width="720">
</p>

## Overview

| | train | val | test | total |
|---|---|---|---|---|
| images | 1,201 | 340 | 170 | **1,711** |
| labeled images | 1,201 | 260 | 170 | 1,631 |
| instances | 12,369 | 2,846 | 197 | **15,412** |
| resolution | 1920×1080 | 1920×1080 | 1920×1080 | — |

* **Classes (3):** `0: car` · `1: truck` · `2: van`
* **Format:** YOLO — one same-named `*.txt` per image with lines of
  `class_id cx cy w h` (normalized to `[0,1]`), `labels/` beside `images/`.
* **Instance size distribution:** 80.9% of instances fall in the 32–64 px side-length
  bucket — a medium-small object regime typical of UAV imagery.
* **Capture structure:** images come from a small number of continuous capture sessions
  (filename prefix = session id, e.g. `1111_0001.jpg`); **train/val share two sessions,
  test is a separate day/session (`0117_*`)**. Frames are split by frame index, not by
  session — users doing protocol-sensitive research (e.g. generalization studies) should
  be aware that neighboring frames of the same video appear across splits.

## Known limitations (stated honestly)

* **80 unlabeled validation images.** All 80 images of sessions `3333(2)`, `4444(2)`,
  `5555(2)` in `val/` have **no label files** (kept for completeness; YOLO dataloaders
  treat them as background images). They are exactly the 30+19+31 frames of those three
  sessions. If you need a fully-labeled val set, filter them out (see below).
* Class imbalance: `car` dominates (79.7% of train instances); `van`/`truck` are minor.
* The test split is small (170 images / 197 instances) and car-dominated (90.9% car).

## Usage

Directory layout is already YOLO-ready:

```
CHUerDrone/
├── train/{images,labels}/
├── val/{images,labels}/
├── test/{images,labels}/
├── CHD_dataset.yaml      # ultralytics dataset config
└── preview/grid_preview.jpg
```

Train with [ultralytics](https://docs.ultralytics.com/):

```bash
# 1) edit path in CHD_dataset.yaml to an ABSOLUTE path on your machine
yolo train model=yolo11n.yaml data=/abs/path/to/CHD_dataset.yaml epochs=150 imgsz=640
```

`CHD_dataset.yaml` (also works with the paper's custom fork — see paper for details):

```yaml
path: /ABSOLUTE/PATH/TO/CHUerDrone   # <-- change me
train: train/images
val: val/images
test: test/images
names:
  0: car
  1: truck
  2: van
```

Python API:

```python
from ultralytics import YOLO
model = YOLO("yolo11n.yaml")
model.train(data="/abs/path/to/CHD_dataset.yaml", epochs=150, imgsz=640)
```

Filter out the 80 unlabeled val images (fully-labeled val) with one-liner per session:

```bash
# e.g. exclude session 3333(2):
mkdir -p val_lab/images val_lab/labels
for f in val/images/*; do
  s=$(basename "$f" | cut -d_ -f1)
  if [[ "$s" != 3333* && "$s" != 4444* && "$s" != 5555* ]]; then
    cp "$f" val_lab/images/; cp "val/labels/$(basename "${f%.*}").txt" val_lab/labels/ 2>/dev/null
  fi
done
```

## Structure & quality notes

* Labels were produced with a labelImg/labelme-style toolchain and manually checked.
* File naming: `<session>_<frame>.jpg`; sessions `1111`, `2222`, `3333(2)`, `4444(2)`,
  `5555(2)`, `0117` correspond to different capture segments.
* Three `classes.txt` files (labelme leftovers, listing car/truck/van) were removed from
  this release; the paper repo keeps them but they are not annotation files.

## Citation

If you use this dataset, please cite the paper (BibTeX placeholder — fill in on
publication):

```bibtex
@article{chuerdrone2026,
  title  = {面向智能交通监控的无人机航拍车辆目标检测优化},
  author = {Tian, Shun and Hu, Wencheng and Lin, Dingli and Ma, Shuangxu and Zhao, Chen},
  journal= {北京交通大学学报},
  year   = {2026}
}
```

## License

This dataset is licensed under the [Creative Commons Attribution 4.0
International License](LICENSE) (CC BY 4.0). You may share and adapt the
material for any purpose, provided that appropriate credit is given, a link to
the license is supplied, and any changes are indicated.

## Acknowledgements

Built on the [ultralytics](https://github.com/ultralytics/ultralytics) YOLO data format.
