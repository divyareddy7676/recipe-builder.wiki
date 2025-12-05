RecipeBuilder: A Multimodal AI System for Real-World Food Quantification and Recipe Generation

RecipeBuilder is an end-to-end multimodal AI system that transforms a single refrigerator photo into a structured, real-world food inventory and generates quantity-aware recipes tailored to the user’s available ingredients. The system bridges computer vision, physical reasoning, and large multimodal models to solve a notoriously challenging problem: estimating actual food volume and weight from 2D images without depth sensors or controlled capture conditions.

The project demonstrates how modern AI systems can be architected to move beyond semantic understanding and perform grounded, numerical, physically meaningful inference in everyday environments.

🌟 What RecipeBuilder Does

With nothing more than a smartphone photo of a refrigerator—and a visible hand for scale—RecipeBuilder performs the following:

Detects the user’s hand and extracts a real-world scale factor using MediaPipe landmarks

Segments every visible item using the Segment Anything Model (SAM)

Labels food items and determines which are packaged vs. whole using Gemini Flash

Extracts true nutrition/quantity metadata for packaged foods using OCR, barcode decoding, and OpenFoodFacts

Predicts real-world volume and weight for whole foods using a fine-tuned Gemini regression model

Builds an aggregated ingredient inventory in standard cooking units

Generates two grounded, quantity-accurate recipes using only the ingredients detected

The pipeline produces transparent intermediate artifacts—scale overlays, segmentation maps, crop previews, OCR text, and structured CSVs—making the system auditable, debuggable, and reliable for real-world testing.

🧠 The Core Models

RecipeBuilder is powered by two fine-tuned Gemini-based models collectively called FoodVolWeighModel, designed specifically for 2D-to-physical-quantity regression.

1. Multi-Class Few-Shot Model

Trained on six MetaFood3D categories, it improves zero-shot reasoning by ~20% and establishes consistent JSON-only outputs.

2. High-Data Single-Class Model (Sweet Potato)

A deeply trained variant using ~12,600 rotational sweet potato samples.
This model—surprisingly—generalizes exceptionally well to many other foods and achieves:

73.58% reduction in volume MAE

76.85% reduction in weight MAE
compared to the zero-shot base model.

In real refrigerator tests, this model produces:

~85% good–very good volume predictions

~68% good–very good weight predictions

Most large errors arise from segmentation failures—not the model itself.

🔍 Why This System Matters

Traditional food-portion estimation requires depth cameras, stereo rigs, controlled lighting, fiducial markers, or multiple calibrated angles. RecipeBuilder eliminates all of that. It leverages:

The user’s hand as a universal scale

SAM as a class-agnostic segmenter

Fine-tuned VLMs for numeric physical prediction

OCR + barcodes to retrieve ground truth

Generative models to produce grounded recipes

The result is a practical, lightweight, and accessible system for real households to reduce food waste and plan meals intelligently.

🧩 A Modular, Auditable Architecture

Each subsystem handles one well-defined task:

Scale calibration

Segmentation

Semantic labeling

Packaged-food extraction

Whole-food regression

Inventory construction

Recipe generation

Failures in one stage do not obscure the rest—allowing precise debugging and future upgrades such as improved SAM fine-tuning, multi-view inputs, or enhanced semantic labeling.

🥗 Final Output: Recipes Grounded in Reality

RecipeBuilder doesn’t hallucinate ingredients or ignore constraints. It produces:

Two recipe ideas

Accurate quantities matched to predicted inventory

Clear, structured Markdown output

Minimal waste

Only pantry staples added when needed

The recipes are practical, reproducible, and tuned to the real contents of the user’s refrigerator.

✨ In Summary

RecipeBuilder is a demonstration of what becomes possible when vision, structured prompting, multimodal fine-tuning, and classical CV are combined thoughtfully. It turns everyday photos into actionable, quantitative intelligence—pushing multimodal AI beyond “understanding images” toward understanding the physical world.