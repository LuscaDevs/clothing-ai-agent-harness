---
name: be-garment-image-fidelity
description: >-
  Enforces garment identity, technical flat/croqui framing, and catalog fidelity
  requirements for AI image generation in Clothing AI. Use when designing,
  implementing, or reviewing sketch/croqui generation prompts, pipelines, or tests.
---

# Backend Standards — Garment & Image Generation Fidelity

## 1. Source Garment Identity
- Preserve reference, category, size, description, collection, and all source attributes present in `data/catalog_normalized.json`.
- **No Fabrication:** Never invent garment characteristics absent from catalog context. Clearly separate factual catalog attributes from generative suggestions.

## 2. Technical Flats & Croqui Constraints
Verify and enforce from product requirements:
- **Required Views:** Front and back views when specified.
- **Full Framing:** Full garment visibility without bottom cropping; consistent positioning and proportions across views and variants.
- **Detail Preservation:** Silhouette, seams, trims, construction details, print placement, and accurate color/print variant mapping.

## 3. Validation & QA Checks
- Make generation constraints explicit and unit-testable where possible.
- Define fallback/validation behavior for malformed or low-quality outputs.
- In QA: state exact test inputs and observed outputs; never claim pixel-perfect correctness from text-only inspection.
