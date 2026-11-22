# Multi-organ segmentation on SegTHOR (study copy)

> **Not my original work.** The scripts in this repository are copied unchanged from
> [valentinogrean/Multi-organ-segmentation-low-resource-environment](https://github.com/valentinogrean/Multi-organ-segmentation-low-resource-environment),
> the implementation for the article *Multi-organ segmentation in a low resource architecture* by
> **Valentin Ogrean and Remus Brad**. I keep this copy to study how they train and evaluate
> single-organ and multi-organ models. All credit for the code and the method belongs to the authors.
> The upstream repository does not state a license, so please refer to it before reusing anything here.

## What the code does

The scripts train and evaluate 3D segmentation networks on the
[SegTHOR](https://competitions.codalab.org/competitions/21145) CT dataset (heart, aorta, trachea, esophagus),
using the [MIScnn](https://github.com/frankkramer-lab/MIScnn) framework
(Müller, D., Kramer, F. *MIScnn: a framework for medical image segmentation with convolutional neural networks and deep learning.*
BMC Med Imaging 21, 12 (2021), https://doi.org/10.1186/s12880-020-00543-7).

- `segthor-single-organ-*.py` train one network per organ.
- `segthor-multiple-organs.py` trains one network for all four organs.
- `segthor-evaluation-*.py` generate segmentations from the trained networks.

The training scripts use MIScnn's standard U-Net architecture, patch-wise 144 x 144 x 64 crops,
z-score normalization, clipping, resampling and data augmentation, with a Tversky + cross-entropy loss
and Dice-based metrics.

## Running it

The scripts expect TensorFlow with a GPU, the `miscnn` package and the SegTHOR training data.
Data and checkpoint paths are hard-coded for the original authors' machine
(for example `/home/vali/src/datasets/multi-organ-segthor-train`), so edit them before running.

## Notes

- I have not published results from this code, and this README makes no performance claims.
- The upstream repository also contains a `utils/` folder that is not included here.
