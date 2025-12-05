RecipeBuilder: A Multimodal AI System for Food Volume and Weight Estimation

RecipeBuilder is an end-to-end AI system that converts a single refrigerator photo into a structured food inventory and generates two quantity-aware recipes based on what the user actually has. The system estimates real-world volume (cm³) and weight (g) of foods without using depth cameras, special markers, or controlled imaging conditions.

RecipeBuilder demonstrates how multimodal models, computer vision, and structured pipelines can together perform practical physical reasoning from everyday 2D images.

Overview of the System

RecipeBuilder processes a refrigerator image through the following steps:

Scale Calibration
The user’s hand is detected using MediaPipe, and wrist-to-fingertip distance is used to calculate a real-world scale factor.

Segmentation
Segment Anything Model (SAM) identifies item-level regions in the refrigerator image.

Item Classification
Gemini Flash labels each segmented item and determines whether it is packaged or a whole food.

Packaged Item Processing
OCR, barcode decoding, and OpenFoodFacts lookup extract true manufacturer-provided quantities.

Whole Food Processing
Crops are passed to a fine-tuned Gemini regression model (FoodVolWeighModel) to estimate volume and weight.

Inventory Construction
All detected items are merged by label and converted into standard cooking units.

Recipe Generation
Gemini generates two recipes that use only the available ingredients and match quantities to minimize food waste.

FoodVolWeighModel

RecipeBuilder uses two fine-tuned multimodal Gemini models:

Multi-Class Few-Shot Model

Trained on six MetaFood3D whole-food categories.
Improves zero-shot Gemini performance by ~20% in MAE.

Single-Class High-Data Model (Sweet Potato)

Trained on ~12,600 annotated images.
Achieves large gains:

73.58% reduction in volume MAE

76.85% reduction in weight MAE

This model generalizes well to many foods and is used in the RecipeBuilder runtime.

Why This System Works

Uses the hand as a natural, universal scale reference

Uses SAM for class-agnostic segmentation

Uses fine-tuned multimodal models for physically grounded numeric prediction

Uses OCR and barcodes for ground-truth packaged quantities

Produces structured, transparent outputs at every stage

Avoids depth cameras, markers, or controlled imaging setups

Key Results from Live Testing

About 85% of volume predictions are good to very good

About 68% of weight predictions are good to very good

Most large errors come from segmentation failures, not the model itself

What RecipeBuilder Delivers

A structured food inventory generated from a single image

Real-world volume and weight estimates

Grounded, quantity-aware recipe ideas

A modular and debuggable system suitable for future extensions