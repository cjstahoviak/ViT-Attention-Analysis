# Vision Transformer Attention Analysis

A look inside a pretrained Vision Transformer (`vit_base_patch16_224` from timm) as it classifies a single image of a red panda. The class token's attention is overlaid on the image for every layer and every head, the mean attention distance of each head is measured layer by layer, and the result is set beside Grad-CAM on a ResNet-50. Lab 3 of ST: Advanced Machine Learning at the University of New Mexico, spring 2025.

**Write-up:** [Vision Transformer Attention Analysis (PDF)](https://calvinstahoviak.com/papers/vit-attention-analysis.pdf) &middot; LaTeX source in [`paper/`](https://github.com/cjstahoviak/ViT-Attention-Analysis-Paper)

<p align="center">
  <img src="notebooks/figures/cnn_vs_vit_comparison.png" width="760" alt="Three panels: the red panda photo, a ResNet-50 Grad-CAM heatmap concentrated on the animal, and the ViT's final-layer attention overlay with a few small bright spots spread across the image.">
</p>

## Findings

- **Attention moves through three phases.** The first two layers attend almost everywhere. By the middle layers (3 to 5) attention has gathered on the red panda, which is probably where the class is settled. In the final layers it collapses onto a few points in the background, sometimes called attention anchors, which likely place the animal in its surroundings.
- **Heads specialise.** Within a layer, different heads attend to different spatial relationships rather than repeating each other.
- **Attention reaches far.** In every head, the mean attention distance settles at around 6 to 7 patches by the later layers: the model builds long-range relationships across the image.
- **The CNN stays local.** Grad-CAM on ResNet-50 stays on the animal itself, while the ViT's final layer looks at a handful of anchor points across the whole image.

## Repository

| Path | Contents |
|------|----------|
| `notebooks/vit_attention.ipynb` | ViT inference, attention maps for every layer and head, overlays, mean attention distance |
| `notebooks/cnn_attention.ipynb` | Grad-CAM on ResNet-50 and the side-by-side comparison |
| `notebooks/Example_AdvML_Lab3_ViT_and_attention.ipynb` | The course's starter notebook, with the lab assignment |
| `notebooks/figures/` | The figures used in the write-up |
| `data/images/` | Test images: three red pandas and six cats |
| `paper/` | The write-up's LaTeX source (a git submodule) |

## Running

The notebooks need Python 3 with PyTorch, torchvision, timm, OpenCV, Pillow, Matplotlib and tqdm. Run them from the `notebooks/` folder: they read images from `../data/images` and write figures to `./figures`. Pretrained weights download on first use. A CUDA GPU helps but is not required.

To fetch the write-up source as well, clone with `git clone --recursive`.
