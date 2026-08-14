# Benchmarking CNN Models

A simple project comparing CNN architectures trained from scratch on the **EMNIST** dataset.

The goal was to objectively compare performance and computational efficiency across models with similar accuracy. The top performer ended up being a fine-tuned transfer learning architecture I previously used in a hackathon (ShuffleNetV2) , which proved to be the most efficient for this task despite maintaining similar accuracy as others.

---

## Overview & Approach

- **Transfer Learning with Pre-trained Weights:** Took some popular CNN models (particularly known for efficiency) with default pre-trained weights, modifying the input (first) and output (last) layers to match EMNIST dimensions and class counts.
- **EMNIST Fine-Tuning:** Re-trained and fine-tuned the models after the above step on the EMNIST dataset.
  
---

## Repository Overview

- `training_models.ipynb` – Loads models, modifies the layers and fine-tunes them on EMNIST.
- `benchmarking_models.ipynb` – Main script to test efficiency and outputs the results in a .csv file.
- `benchmark_results.csv` – A sample results .csv file.
- `models/` & `custom_emnist/` – The trained models.

---

If running locally, update the PATH variable to 'local_path':

Otherwise, you can test it on [Kaggle](https://www.kaggle.com/code/meisyguy/benchmarking-models).

---

## 📈 Benchmark Results

Below is a summary of the evaluation metrics in one of the runs:

<img width="451" height="139" alt="screenshot_1786734449" src="https://github.com/user-attachments/assets/f047eb27-57aa-4d72-aae2-800252cb7c86" />

