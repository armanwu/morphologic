# MORPHOLOGIC

**A Blender Python-based computational design tool for exploring architectural form, materiality, light, and atmosphere through generative algorithms.**

## Overview

MORPHOLOGIC is an experimental computational design tool developed with Blender and Python. It explores architectural morphology through rule-based geometric transformations, controlled randomness, and adaptive design refinement.

The system integrates procedural form generation, material exploration, and dynamic lighting within a unified computational design environment.

## Morphological Rules

The system provides eight independently configurable morphological operations organized into three categories:

| Category | Operations |
|---|---|
| Composition | Addition, Stacking, Rotation |
| Carving | Subtraction, Slicing |
| Deformation | Tapering, Shearing, Twist |

These operations can be combined to generate diverse architectural compositions through controlled geometric variation.

## Features

- Procedural architectural mass generation
- Eight configurable morphological operations
- O, U, and L-shaped subtraction
- Boolean-based angular slicing
- Single Design and Design Gallery modes
- Adaptive Refinement with genome locking and diversity filtering
- Adjustable geometric parameters and parameter locking
- Seed-based reproducible design generation
- Six material options: Wood, Concrete, Metal, Stone, White Plaster, and Terracotta
- Automatically matched platform materials
- Dynamic sun positioning based on geographic location, date, and time
- Adjustable north orientation
- Independent sun, studio fill, and ambient light intensity controls
- Interactive material and lighting updates without geometry regeneration
- Cycles rendering

## Requirements

- Blender 5.2.1 LTS
- Blender built-in Python environment

## Usage

1. Open Blender and navigate to the Scripting workspace.
2. Load and run the MORPHOLOGIC Python script.
3. Press `N` in the 3D Viewport and select the Morphologic panel.
4. Configure geometric parameters and morphological rules.
5. Generate, compare, and select design alternatives.
6. Refine the selected design through controlled geometric variation.
7. Explore different materials and lighting conditions.

## Design Methodology

Generate → Compare → Select → Refine → Explore

MORPHOLOGIC combines computational generation with architectural judgment through an iterative design exploration process.

## Research Context

MORPHOLOGIC investigates the relationship between computational logic, geometric transformation, architectural composition, materiality, and spatial atmosphere.

It serves as an experimental platform for generative architectural design and research through design, emphasizing the interaction between mathematical operations and architectural experience.

**Form × Material × Light × Atmosphere**

## License

See the LICENSE file for details.