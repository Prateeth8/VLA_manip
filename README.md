# VLA_manip

Predicting manipulator actions using a single camera sequence with the VLA model.

## Overview

This repository contains a prototype for training a vision-language-action (VLA) model that learns to predict robot manipulator actions from visual observations and text prompts. The core implementation is provided in `code/vla_v1.ipynb`.

## Project Structure

- `code/vla_v1.ipynb` - Main notebook with dataset loading, model definition, training, and testing routines.
- `README.md` - Project documentation.
- `requirements.txt` - Python dependencies for the notebook.

## Dependencies

Install required Python packages with:

```bash
pip install -r requirements.txt
```

## Usage

1. Open the notebook:

```bash
jupyter notebook code/vla_v1.ipynb
```

2. Update the dataset paths if needed:
   - Training uses `data/expert_demos.pkl` by default.
   - Testing expects the local Kaggle dataset path in the notebook, but you can change it to your own local file path.

3. Run the notebook cells sequentially to train and evaluate the model.

## Notes

- The notebook currently expects a local LLM model checkpoint available via `get_local_llm_path()` under `/kaggle/input/`.
- If the expected dataset or model files are not available, the code will fallback to dummy data and warn about missing weights.
- For best results, run this on a machine with a CUDA-capable GPU.

## License

See `LICENSE` for license details.
