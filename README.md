# SPLG-Mamba Prediction Maps

This package provides the saliency prediction maps of **SPLG-Mamba** on three ORSI-SOD benchmarks.

Our paper has been published in **IEEE Transactions on Geoscience and Remote Sensing (TGRS), Volume 64, 2026**.

**Paper:** [SPLG-Mamba: Structure-Preserving Local–Global Mamba Network for Salient Object Detection in Optical Remote Sensing Images](https://doi.org/10.1109/TGRS.2026.3749809)

## Contents

```text
SPLG-Mamba_prediction_maps/
├── ORSSD/      # 200 prediction maps
├── EORSSD/     # 600 prediction maps
└── ORS-4199/   # 2199 prediction maps
```

The file names follow the corresponding test images and ground-truth masks in each dataset. All maps are stored as grayscale PNG saliency maps.

## Usage

These maps are shared for reproducible comparison and academic research. They can be evaluated with standard SOD metrics such as MAE, S-measure, weighted F-measure, maximum F-measure, E-measure, and mean F-measure.

## Citation

If these prediction maps are useful for your research, please cite our paper using the official IEEE BibTeX entry:

```bibtex
@ARTICLE{11770384,
  author={Xu, Yi and Hou, Ruichao and Ren, Tongwei and Wu, Gangshan},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  title={SPLG-Mamba: Structure-Preserving Local–Global Mamba Network for Salient Object Detection in Optical Remote Sensing Images},
  year={2026},
  volume={64},
  number={},
  pages={5651013-5651013},
  keywords={Modeling;Remote sensing;Object detection;Art;Decoding;Propagation;Training;Educational institutions;State-space methods;Visualization;Feature fusion;Mamba;optical remote sensing images (ORSIs);salient object detection (SOD);structural preservation},
  doi={10.1109/TGRS.2026.3749809}
}
```
