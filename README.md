# Garbage Classification with Transfer Learning
https://github.com/SDAIAAcademy
## Project
A model that looks at a photo of a piece of waste and says which material it is (cardboard, glass, metal, paper, plastic, trash). It could help recycling apps or smart bins sort waste.

## Dataset
- Kaggle: https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification
- Images: XXXX
- Classes: 6 (cardboard, glass, metal, paper, plastic, trash)
- Split: stratified 70% train / 15% validation / 15% test (seed 42). The test set is used only before and after training.

## Model
Pretrained ResNet-18 (ImageNet) with a new final linear layer, all layers trained.
Settings: 8 epochs, learning rate 3e-4 (Adam), batch size 32, image size 224, random horizontal flip.

## Results
![curves](curves.png)

Training loss fell steadily from 0.67 to 0.07 and training accuracy reached 97.8%, but validation loss stopped improving around epoch 5 (about 0.36) and then fluctuated, with validation accuracy peaking at 91.6% in epoch 7 and dropping to 85.5% in epoch 8. The growing gap between training and validation shows mild overfitting.

| Metric | Before training | After training |
|---|---|---|
| Loss | 1.8885 | 0.3929 |
| Accuracy | 0.2132 | 0.8763 |
| Precision (macro) | 0.0904 | 0.8476 |
| Recall (macro) | 0.1556 | 0.8854 |
| F1 (macro) | 0.0892 | 0.8579 |

![confusion matrix](confusion_matrix.png)

What changed and why: Before training, the model scored 21.3% accuracy and a loss of 1.89, which is close to random guessing for 6 classes. After training, accuracy rose to 87.6%, loss dropped to 0.39, and F1 rose from 0.09 to 0.86. This happened because the pretrained ResNet-18 already knows useful image features, so training only had to teach the new final layer to map those features to the six waste classes.

## How to run
Open `project.ipynb` in Colab, set the runtime to GPU, run all.
