# ECG Image Classification for the BHF Challenge

This repository contains the training and inference notebooks for classifying ECG images in the 2024 British Heart Foundation (BHF) Data Science Centre ECG Challenge.

## Published paper

**Knowledge augmentation via synthetic data: A framework for ECG image classification**

Xiaoyu Wang, Ramesh Nadarajah, Zhiqiang Zhang, and David Wong. *Biomedical Signal Processing and Control*, 126 (Part A), Article 110879, 2026.

- [Journal article (DOI: 10.1016/j.bspc.2026.110879)](https://doi.org/10.1016/j.bspc.2026.110879)
- [arXiv preprint](https://arxiv.org/abs/2507.21968) · [Preprint PDF](https://arxiv.org/pdf/2507.21968)

## Method and challenge result

The Knowledge Augmentation framework uses two training stages. Stage I pretrains the model on ECG images from multiple sources to learn ECG morphology. Stage II fine-tunes it for multilabel classification of myocardial infarction (MI), atrial fibrillation (AF), hypertrophy (HYP), conduction disturbance (CD), and ST/T changes (STTC). The challenge uses synthetic, photo-like ECG images rendered from PTB-XL recordings with GenECG. [Challenge dataset on Kaggle](https://www.kaggle.com/competitions/bhf-data-science-centre-ecg-challenge/overview) · [GenECG dataset](https://huggingface.co/datasets/edcci/GenECG)

The paper reports **0.9677 macro-AUROC** on the hidden challenge test set for the ConvNeXt model. The BHF Data Science Centre named Xiaoyu Wang the challenge winner. [Official winner announcement](https://bhfdatasciencecentre.org/news-and-events/and-the-winners-of-the-imaging-open-challenge-are/)

## Notebooks

| Experiment | ECG pretraining | Five-fold fine-tuning | Inference |
| --- | --- | --- | --- |
| ConvNeXt-Base | [Pretrain](bhf-paper-mainresult-pretrain.ipynb) | [Train](bhf-paper-mainresult-train.ipynb) | [Test](bhf-paper-mainresult-test.ipynb) |
| ResNet-50 | [Pretrain](bhf-paper-mainresult-resnet-pretrain.ipynb) | [Train](bhf-paper-mainresult-resnet-train.ipynb) | [Test](bhf-paper-mainresult-resnet-test.ipynb) |
| Swin Transformer | [Pretrain](bhf-paper-mainresult-swin-pretrain.ipynb) | [Train](bhf-paper-mainresult-swin-train.ipynb) | [Test](bhf-paper-mainresult-swin-test.ipynb) |
| Vision Transformer (ViT) | [Pretrain](bhf-paper-mainresult-vit-pretrain.ipynb) | [Train](bhf-paper-mainresult-vit-train.ipynb) | [Test](bhf-paper-mainresult-vit-test.ipynb) |
| ConvNeXt with resize-only input | Uses ConvNeXt Stage I weights | [Train](bhf-paper-ablation-nopreprocess-train.ipynb) | [Test](bhf-paper-ablation-nopreprocess-test.ipynb) |
| ConvNeXt with real-image pretraining | Uses a separate Stage I checkpoint | [Train](bhf-paper-ablation-nosynthdata-train.ipynb) | [Test](bhf-paper-ablation-nosynthdata-test.ipynb) |
| ConvNeXt without ECG pretraining | ImageNet initialization | [Train](bhf-paper-ablation-withoutstage1-train.ipynb) | [Test](bhf-paper-ablation-withoutstage1-test.ipynb) |

The pretraining notebooks include synthetic images rendered from CODE15% waveforms and several scanned ECG datasets. The ConvNeXt fine-tuning notebook loads `best_model_CardiovascularECG.pth`, and the ResNet-50 notebook loads `best_model_CODE15.pth`. The Swin and ViT fine-tuning notebooks initialize from ImageNet weights via `timm`.

## Running the notebooks

Use a Python GPU notebook environment with PyTorch, torchvision, timm, NumPy, pandas, scikit-learn, and Pillow. The notebooks also use Albumentations and tqdm for pretraining, Weights & Biases for fine-tuning sweeps, and OpenCV and Ultralytics for inference.

1. Download the challenge files from Kaggle. Mount the image folders and `train_final.csv` or point the notebook at their local paths. To run ECG pretraining, mount the source image folders and labels referenced in the pretraining notebook.
2. Prepare the training images for the selected experiment. The main fine-tuning notebooks read images processed with region-of-interest cropping and contrast enhancement (CLAHE). The resize-only ablation uses resized images. Update the `/kaggle/input/` paths and select the initialization weights specified by the notebook.
3. Run the fine-tuning notebook and retain the `best_model_epoch.pth` checkpoint for each fold. In the matching test notebook, set `model_paths` to these checkpoints and configure the test-image paths. The test notebooks initialize the YOLO detector from `ECGyolov8x.pt`. Some also load `sam2_t.pt` for SAM 2. Run inference to write `submission.csv`.

## Citation

```bibtex
@article{wang2026knowledge,
  title   = {Knowledge augmentation via synthetic data: A framework for {ECG} image classification},
  author  = {Wang, Xiaoyu and Nadarajah, Ramesh and Zhang, Zhiqiang and Wong, David},
  journal = {Biomedical Signal Processing and Control},
  year    = {2026},
  volume  = {126},
  pages   = {110879},
  doi     = {10.1016/j.bspc.2026.110879}
}
```
