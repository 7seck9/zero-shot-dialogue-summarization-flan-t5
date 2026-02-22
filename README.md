# Zero-Shot Dialogue Summarization using FLAN-T5

## Overview
This project demonstrates zero-shot dialogue summarization using FLAN-T5, an instruction-tuned transformer model. The goal is to summarize conversations without fine-tuning the model, using only prompt-based inference.

## Model Used
- FLAN-T5 (Text-to-Text Transformer)
- Encoder–Decoder architecture
- Instruction-tuned for zero-shot tasks

## Approach
1. Loaded a pre-trained FLAN-T5 model and tokenizer.
2. Designed a prompt template to instruct the model to summarize dialogue.
3. Tokenized the input conversation.
4. Generated an abstractive summary using beam search decoding.
5. Decoded and displayed the final summary.

## Zero-Shot Learning
No fine-tuning or task-specific training was performed. The model relies entirely on natural language instructions provided in the prompt.

## Tools & Libraries
- Python
- Hugging Face Transformers
- PyTorch
- Google Colab (GPU)

## Example Output
Shivansh implemented zero-shot summarization using FLAN-T5.


## Learning Outcome
This project helped in understanding:
- Large Language Models (LLMs)
- Transformer encoder-decoder architecture
- Prompt engineering
- Zero-shot inference
- Text generation and decoding strategies
