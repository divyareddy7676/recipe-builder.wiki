# FoodVolWeighModel Multi-Class Training
This model is the first version of the FoodVolWeighModel. It was trained using a few-shot, multi-class dataset created from the MetaFood3D collection. The goal of this model is to teach a Gemini multimodal regressor to predict volume (cm³) and weight (g) for a variety of whole foods, even with limited samples per class. It serves as the baseline model for the larger system and helps establish the feasibility of supervised fine-tuning for physical reasoning tasks.

## Dataset and Preprocessing
The multi-class dataset was constructed using six whole-food categories extracted from MetaFood3D. Items included apples, bananas, asparagus, beans, bell peppers, and avocados. Images were cropped to isolate food items, downsampled using LANCZOS, and paired with dimensional metadata derived from calibration markers. Approximately 4,537 samples were collected, with a stratified 90/10 split to maintain class balance.

## Training Procedure
Training was performed on Gemini Flash 2.5 using a parameter-efficient LoRA configuration. The model learned to respond in strict JSON format with two numeric fields. Despite limited samples per category, training and validation losses decreased steadily, showing the model could generalize across food shapes while producing stable structured outputs.

## Model Performance
The multi-class model reduced mean absolute error by approximately 18% for volume and 21% for weight compared to the zero-shot Gemini model. It produced valid JSON structure in over 98% of outputs. Performance varied across classes due to dataset imbalance, with apples and bananas performing best, and asparagus and beans showing higher error due to limited samples and complex shapes.

## Role in the Full RecipeBuilder Pipeline
This model demonstrated that supervised multimodal fine-tuning could produce stable, physically meaningful predictions. Although later replaced by the more accurate single-class model, it validated the system design and provided early insights into scale reasoning, density priors, and structured output enforcement
## Notebook Link
[Open the Multi-Class Training Colab](https://github.com/divyareddy7676/recipe-builder/blob/main/notebooks/FoodVolWeighModel%20multi-class%20training%20colab%20with%20testing%20results.ipynb)
