[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/qT3Kmf07)
[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=24069075&assignment_repo_type=AssignmentRepo)

# Image Generator using Stable Diffusion

## Overview

This project is an AI-powered image generation application built using Stable Diffusion. The application accepts a text prompt from the user and generates a corresponding image using the Stable Diffusion v1.5 model.

The generated images are automatically stored in a separate `result` folder with unique filenames.

---

## Features

* Generate images from text descriptions
* Uses Stable Diffusion v1.5
* Saves generated images automatically
* Creates a dedicated `result` folder
* Uses UV for project and dependency management
* Supports CPU and GPU execution

---

## Technologies Used

* Python
* Stable Diffusion
* Diffusers
* PyTorch
* Transformers
* Accelerate
* Matplotlib
* UV Package Manager

---

## Project Structure

```text
image-generator-prameesha04/
│
├── result/
│   └── generated_YYYYMMDD_HHMMSS.png
│
├── main.py
├── requirements.txt
├── pyproject.toml
├── uv.lock
└── README.md
```

## Installation

### Initialize Project

```bash
uv init
```

### Install Dependencies

```bash
uv add -r requirements.txt
uv add matplotlib
```

## Required Packages

```text
torch
diffusers
transformers
accelerate
matplotlib
pillow
```

## Running the Application

```bash
uv run main.py
```

## Usage

1. Run the application.
2. Enter a text description when prompted.
3. Wait for the model to generate the image.
4. The generated image will be saved inside the `result` folder.

### Example Prompt

```text
A futuristic city with flying cars at sunset
```

## Output

Example output file:

```text
result/generated_20260603_151234.png
```

## How It Works

1. The application loads the Stable Diffusion v1.5 model.
2. The user enters a text prompt.
3. The model converts the text prompt into an image.
4. The image is saved with a timestamp-based filename inside the `result` directory.

## Future Enhancements

* Graphical User Interface (GUI)
* Multiple image generation
* Custom image sizes
* Style selection
* Web-based deployment using Flask or Streamlit

## Author

**Prameesha P**

B.Tech Computer Science and Business Systems
