<p align="center"><strong>ML4SCI</strong></p>

# Electron/Photon Classification and Self-Supervised Learning for Vision Transformers  

## Common Task 1: Electron/Photon Classification  

In this task, a **ResNet-15** architecture was trained to classify electrons and photons. The key details are as follows:  

- **Model Architecture**: ResNet-15  
- **Training Duration**: 20 epochs  
- **Loss Function**: Binary Cross Entropy  
- **Training Code**: Available in [common_task.ipynb](./common_task.ipynb)  
- **Performance Metrics**: The plots below illustrate epoch-wise training and validation **ROC-AUC score, accuracy, and loss**, generated in [plots.ipynb](./plots.ipynb).  
- **ROC Curves**: ROC curves for each epoch are available in [common_task.ipynb](./common_task.ipynb).  

<p align="center">
  <img src="images/common_task_metrics.png" alt="Training Metrics" />
</p>

---  

## Specific Task: Self-Supervised Pretraining and Fine-Tuning  

For this task, a **ResNet-15** model was **pretrained using self-supervised learning** and then fine-tuned with supervision. The primary objective was to **learn meaningful representations** from unlabeled data before applying supervised learning.  

### Self-Supervised Learning Techniques  
Two prominent self-supervised techniques were implemented:  

1. **[SimCLR](https://arxiv.org/abs/2002.05709)**  
2. **[VICReg](https://arxiv.org/abs/2105.04906)**  

Both methods successfully generated **high-quality representations**, as demonstrated by strong performance during **linear probing**.  

### Handling Large Unlabeled Data  
Due to the sheer volume of unlabeled data, it was divided into **three subsets**, and the model was trained for **50 epochs per subset**. The data partitioning scripts are available in the [./data](./data) directory.  

---

### SimCLR Pretraining  

- **Pretraining Code**: Available in [./simclr/pretraining](./simclr/pretraining)  
- **Linear Probing and Fine-Tuning**:  
  - Linear probing: [simclr-pretrained-linear.ipynb](./simclr/simclr-pretrained-linear.ipynb)  
  - Full fine-tuning: [simclr-pretrained-full.ipynb](./simclr/simclr-pretrained-full.ipynb)  
- **Loss Progression**: The plot below shows the SimCLR pretraining loss over time.  

<p align="center">
  <img src="images/simclr_training.png" alt="SimCLR Pretraining Loss" />
</p>

---

### VICReg Pretraining  

- **Pretraining Code**: Available in [./vicreg/pretraining](./vicreg/pretraining)  
- **Linear Probing and Fine-Tuning**:  
  - Linear probing: [vicreg-pretrained-linear.ipynb](./vicreg/vicreg-pretrained-linear.ipynb)  
  - Full fine-tuning: [vicreg-pretrained-full.ipynb](./vicreg/vicreg-pretrained-full.ipynb)  
- **Loss Progression**: The plot below shows the VICReg pretraining loss over time.  

<p align="center">
  <img src="images/vicreg_training.png" alt="VICReg Pretraining Loss" />
</p>

---

### Performance Comparison: SimCLR vs. VICReg vs. No Pretraining  

The following plots compare the performance of **SimCLR, VICReg, and a baseline model without pretraining**. The results demonstrate that **self-supervised pretraining enhances model performance**, as linear probing alone achieves comparable accuracy to full supervised fine-tuning.  

<p align="center">
  <img src="images/simclr_vicreg_metrics.png" alt="Comparison of Self-Supervised Techniques" />
</p>

---

## Exploring Vision Transformers: Masked Autoencoders  

Since this project focuses on **vision transformers**, **self-supervised learning on transformers** was also explored using **[Masked Autoencoders (MAE)](https://arxiv.org/abs/2111.06377)**.  

- **Challenges**: Effective pretraining was not achieved, but further optimization in training strategies may yield improved results.  
- **Future Work**: Investigating enhanced **masking strategies, better augmentation techniques, and optimized training pipelines** could help improve masked autoencoder performance.  

The current performance metrics for the **MAE-based approach** are shown below:  

<p align="center">
  <img src="images/mae_metrics.png" alt="Masked Autoencoder Performance" />
</p>
