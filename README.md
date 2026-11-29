# Cartoon Face Generation with GANs

**Python · PyTorch · Deep Learning · Generative Models**

A convolutional generative adversarial network (GAN) project for generating cartoon-style face images. It explores adversarial training through a generator, a discriminator, and visual inspection of synthesized samples.

## Highlights
- Generator and discriminator networks implemented in PyTorch.
- Training loop, sample generation, and checkpoint-saving logic.
- Image preprocessing and visualization within a Jupyter notebook.
- Exploratory image-quality evaluation code.

## Generated samples
Examples from the project's generated-image archive:

| Sample 1 | Sample 2 | Sample 3 |
| :---: | :---: | :---: |
| ![Generated cartoon face sample 1](assets/samples/sample_01.png) | ![Generated cartoon face sample 2](assets/samples/sample_02.png) | ![Generated cartoon face sample 3](assets/samples/sample_03.png) |

More examples are in `assets/samples/`.

## Repository structure
- `notebooks/cartoon_face_gan.ipynb` — model architecture, training, image generation, and evaluation experiments.
- `assets/samples/` — selected generated images.
- `requirements.txt` — Python dependencies.

## Getting started
1. Open the notebook in Google Colab or a compatible Jupyter environment.
2. Install the packages in `requirements.txt`.
3. Provide a training-image dataset and update the notebook's dataset/Google Drive paths, including `ZIP_DIR`.
4. Run the notebook sections in order. A GPU runtime is recommended for training.

The training dataset and full model-checkpoint archive are separate from this repository.

**Project context:** University artificial intelligence coursework.
