# DV2586 Deep Machine Learning Project

# Name: Santhosh Birada
# Email: sabi23@student.bth.se
# coordination number: 20030726-T057

## Transfer Learning for Skin Lesion Segmentation: Comparing Pretrained CNN Encoders combined with a U-Net decoder on ISIC 2018 dataset

In this project, skin lesions are segmented from the given dermoscopy dataset using transfer learning.
I tested fine-tuning a U-Net as decoder with three ImageNet-pretrained CNN encoder: MobileNetV2, ResNet-18 and ResNet-32. The encoder is set as frozen for the first 5 epochs, then the whole encoder and decoder network is trained together.
The goal is to compare the three pretrained encoders (MobileNetV2, ResNet-18, ResNet-34) and run an augmentation study on the best model combination to measure how much augmentation helps. The task is to outline the lesion (image segmentation), not to diagnose melanoma.

## Files
- `DL_Project_Skin_Lesion_Segmentation.ipynb` - the notebook which contains the project code (run this).
- `requirements.txt` - Python packages and libraries.
- `data/` - leaving it as empty folder for formatting and  also due to the size restrictions to submit in canvas. Please download the ISIC 2018 Task 1 dataset with validation, train and test along with ground truth files (2594 train / 100 val / 1000 test). Here is the link to download the dataset: https://challenge.isic-archive.com/data/#2018
- `outputs/` - plots, metrics table and training histories produced by the notebook.
- `saved_models/` - best checkpoint for each model combinations (`.pth`).
- `DL_report (2).pdf` - report for the project as pdf.

## How to run
If your machine has a GPU, the code autodetects and uses it, otherwise you can run it on CPU but will be more than 10 times slower than GPU run. 
Create a venv and install the libraries and packages inside requirements.txt file: pip install -r requirements.txt
Then, setup the python kernel to python inside the created venv and hit run all.
