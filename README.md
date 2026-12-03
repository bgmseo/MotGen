# MotGen

MotGen is a bacterial motility generator. It combines MATLAB image analysis with a conditional generative adversarial network (GAN) in PyTorch.

![Schematic](https://github.com/bgmseo/MotGen/assets/118337203/64635022-256d-43b4-8b75-b805f9378bc9)

## What is in this repository

- `BacTracking/`: MATLAB code that finds and tracks moving bacteria in a TIFF stack. `tracktest_BGM.m` runs `locatebeads.m` and `trackbeads.m`, and saves the tracks (position, area, frame). `trackmovie.m` draws the tracks on the video, but it needs an old MATLAB version (`avifile`) and an `imageread` function that is not included.
- `ML/generatemotility.ipynb`: generates motility statistics for a chosen pH and temperature with a trained generator.
- `ML/Motility_Prediction.ipynb`: estimates the pH and temperature that move two motility features toward a target, using the gradient of the trained generator.
- `ML/VectorData_loader.py`: small PyTorch dataset helpers.
- `ML/env_map2`: mean and standard deviation used for normalization. This file is from a nine-feature training run, so it does not match the notebooks, which use ten features.

## What is not in this repository

These files are needed to run the two notebooks, and are not here at the moment:

- the trained generators (`ML/models/GGG_final` and `ML/models/GG_final`)
- the normalization file for the ten-feature model
- the training and test data, and the training notebook
- the sample video (`exp126_8bit.tif`) and the code that computes motility features from tracks

## Requirements

- Python with `torch`, `numpy`, `matplotlib`, `seaborn`
- MATLAB with the Image Processing Toolbox (tracking only)

## Usage

1. Tracking: put your 8-bit TIFF stack in `BacTracking/`, set the file name in `tracktest_BGM.m`, and run it.
2. Notebooks: put the trained generators in `ML/models/` and the matching normalization file at `ML/env_map2`, then run from the `ML` folder. If a file is missing or does not match, the notebook stops and says which one.

## Contact

If you have any questions or problems, please contact bgm.seo AT snu.ac.kr.
