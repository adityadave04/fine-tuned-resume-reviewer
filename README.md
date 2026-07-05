# AI Resume Reviewer using TinyLlama + LoRA

## Overview

This project fine-tunes TinyLlama-1.1B using LoRA (PEFT) and Unsloth on a custom resume review dataset.

The model provides:
- Resume strengths
- Weaknesses
- Improvement suggestions
- Overall resume score

## Technologies

- Python
- Google Colab
- TinyLlama
- LoRA (PEFT)
- Unsloth
- Hugging Face Transformers
- TRL
- Datasets

## Dataset

- 300 custom-generated resume review examples

## Training

- Base Model: TinyLlama-1.1B
- LoRA Rank: 16
- Epochs: 2
- Batch Size: 2
- GPU: Tesla T4

## Results

The project demonstrates parameter-efficient fine-tuning of an open-source LLM using LoRA.

## Future Improvements

- Larger and more realistic dataset
- Gradio web interface
- Hugging Face model deployment