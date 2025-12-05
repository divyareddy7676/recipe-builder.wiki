# RecipeBuilder System Application

The RecipeBuilder App is the complete inference pipeline that transforms a refrigerator image into a structured ingredient inventory and generates two quantitative, grounded recipes. It integrates scale estimation, segmentation, classification, OCR, barcode processing, regression modeling, and recipe generation.

## Scale Calibration

RecipeBuilder uses MediaPipe Hands to detect wrist-to-fingertip length.
The system converts pixel distance→inches to compute a real-world scale used for all later predictions.

### Why this matters

A 2D image alone contains no size information; hand calibration provides an absolute physical reference.

## Segmentation (SAM: Segment Anything Model)

The pipeline uses SAM to identify each object in the refrigerator.
Masks are filtered using:

IoU threshold

Stability threshold

Minimum mask area

Clean crops are extracted for classification and regression.

## Packaged vs Whole-Food Classification

Gemini Flash labels each item.
This determines which processing branch the item will follow:

Packaged → OCR + Barcode + OpenFoodFacts

Whole food → FoodVolWeighModel regression

## Packaged Item Processing

Packaged foods get real ground truth via:

OCR (text like “NET WT 453 g”)

Barcode decoding

OpenFoodFacts metadata retrieval

Their values do not need estimation and are typically exact.

## Whole-Food Regression

Whole foods are passed to FoodVolWeighModel with:

Cropped image

Real-world width

Real-world height

The model predicts volume and weight, which are validated for plausibility.

## Inventory Creation

All items are grouped by label:

Total weight summed

Total volume summed

Converted to kitchen units (grams, lbs, cups)

This creates a complete structured ingredient list.

## Recipe Generation

Gemini generates two recipe ideas using:

Only the detected ingredients

Quantities close to estimated amounts

Clean Markdown recipe format

Limited additions (salt, oil, spices)

The output is practical, realistic, and personalized.

🔗 HOW TO LINK THESE PAGES FROM YOUR MAIN PAGE

Add this to your main page:

## Related Pages
- [[FoodVolWeighModel Multi-Class Training]]
- [[FoodVolWeighModel Sweet Potato Training]]
- [[RecipeBuilder System App]]


GitHub Wiki will automatically create navigation links.

If you want, I can also generate:

✔ A Wiki sidebar
✔ A “How to Run the System” page
✔ A Dataset reference page

Just tell me!

generate code kind with # then i can copy paste