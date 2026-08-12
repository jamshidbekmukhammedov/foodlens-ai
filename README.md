# FoodLens AI

AI-powered food recognition and nutrition analysis application built with PyTorch, MobileNetV2, and Gradio.

FoodLens AI uses computer vision to identify food from uploaded images and provides estimated nutrition information, meal insights, and goal-based analysis.

## Current Features

- Food image classification across 20 food categories
- MobileNetV2 transfer learning and fine-tuning
- 86.36% test accuracy on 5,000 test images
- Top-5 food predictions with confidence scores
- Estimated calories, protein, carbohydrates, and fat
- Automated meal insights
- Goal-based analysis:
  - Balanced Eating
  - High Protein
  - Lower Calorie
  - Lower Carb
- Unsupported food detection using:
  - Softmax confidence
  - Feature embedding similarity
  - Per-class similarity thresholds
  - Classifier-centroid agreement
- Interactive Gradio web interface

## Tech Stack

- Python
- PyTorch
- Torchvision
- MobileNetV2
- Food-101
- NumPy
- Scikit-learn
- Gradio
- Google Colab

## Model Performance

| Metric | Result |
|---|---:|
| Food Classes | 20 |
| Training Images | 12,000 |
| Validation Images | 3,000 |
| Test Images | 5,000 |
| Correct Test Predictions | 4,318 / 5,000 |
| Test Accuracy | **86.36%** |

## Model Pipeline

Food Image → Image Preprocessing → MobileNetV2 → Food Prediction → OOD Validation → Nutrition Estimation → Meal Insights → Goal-Based Analysis

## Status

FoodLens AI is currently developed as a portfolio AI/Computer Vision project.

## Disclaimer

Nutrition values are approximate reference estimates and may vary depending on ingredients, recipe, preparation method, and portion size.
