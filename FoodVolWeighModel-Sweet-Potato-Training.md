# FoodVolWeighModel Single Class Sweet Potato
This high-data single-class model is the strongest version of FoodVolWeighModel.
Despite being trained on just one food type, it generalizes extremely well due to the geometric complexity of sweet potatoes.

It is the primary model used in the live RecipeBuilder system.

## Dataset Creation

The dataset was built from ~100 rotating video sequences of 50 different sweet potatoes, resulting in:

12,600+ training frames

1,791 validation frames

### Ground-truth collection

Weight: digital scale

Volume: water displacement

Real-world dimensions recorded for every sample

The dataset includes diverse shapes: curved, tapered, multi-lobed, irregular, thick, thin — giving the model deep exposure to volumetric variation.

## Training Process

Training used Gemini Flash 2.5 + LoRA (rank 4) with structured function-call prompts.

Training stability

Smooth monotonic convergence

Training and validation losses nearly identical

JSON format adhered to >99%

## Model Performance

Compared to zero-shot Gemini:

73.58% reduction in volume MAE

76.85% reduction in weight MAE

~75% reduction in proportional (MAPE) error

This model also displayed dramatically reduced outlier predictions compared to the multi-class model.

## Why It Generalizes So Well

Sweet potatoes have:

Many possible shapes

Curved, thick, thin, bent, or multi-lobed forms

Strong silhouette variations

This variety teaches strong shape-to-volume reasoning that transfers well to many other foods like apples, tomatoes, peppers, bananas, lemons, etc.

## Role in RecipeBuilder

This model is used at inference time for whole-food prediction.

Reasons:

Highest accuracy

Most stable under real refrigerator conditions

Handles wide variety even outside its training class

Failures mostly arise from segmentation mistakes, not the model itself.
## Notebook Link
[Open the Sweet Potato Training Notebook](../blob/main/notebooks/FoodVolWeighModel%20sweet%20potato%20training%20colab%20with%20testing%20results.ipynb)
