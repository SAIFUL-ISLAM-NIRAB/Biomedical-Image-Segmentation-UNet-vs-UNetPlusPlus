# Biomedical Image Segmentation: Comparing U-Net and UNet++

In this project, I implemented and compared two popular medical image segmentation architectures—**U-Net** and **UNet++**—on the **CVC-ClinicDB** colonoscopy dataset using PyTorch. Since medical datasets are often limited in size, I also applied spatial data augmentations (`Albumentations`) to help the models generalize better.

## Dataset & Setup
* **Dataset:** CVC-ClinicDB (612 RGB images with corresponding binary ground truth masks)
* **Train / Validation Split:** 80% Training (489 images) / 20% Validation (123 images)
* **Backbone:** ResNet34 (Pre-trained on ImageNet)
* **Loss Function:** Binary Dice Loss
* **Optimizer:** Adam (`lr=0.0005`, Batch Size = 8, Epochs = 15)

## Results & Observations

| Architecture | Encoder | Best Val Dice Score | Lowest Train Loss |
| :--- | :---: | :---: | :---: |
| **U-Net** | ResNet34 | **0.8807** | 0.1554 |
| **UNet++** | ResNet34 | **0.8751** | **0.1358** |

**Key Takeaways:**
* Both models achieved strong segmentation accuracy (~88% Dice similarity) despite the relatively small dataset size.
* **UNet++** converged faster in early epochs (reaching `0.8026` Dice by Epoch 3) and achieved a lower overall training loss (`0.1358`), while standard **U-Net** slightly edged out in peak validation Dice (`0.8807`) within 15 epochs.
* **Error Analysis:** In qualitative testing, UNet++ detected a minor false-positive artifact caused by specular light reflection on the tissue surface, which can be effectively filtered out using morphological post-processing (`cv2.MORPH_OPEN`).

## Visual Comparison
Below is a side-by-side comparison of the original image, the ground truth mask, and the predictions from both models:

![Model Comparison](comparison_result.png)

## Tools Used
* Python, PyTorch, `segmentation-models-pytorch`
* OpenCV, Albumentations, Scikit-learn, Matplotlib
