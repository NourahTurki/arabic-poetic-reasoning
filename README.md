# arabic-poetic-reasoning
# Arabic Poetic Reasoning

An Arabic AI project for generating suitable poetic verses based on semantic scenarios and emotional situations using NLP and Large Language Models (LLMs).

---

## Project Idea

The goal of this project is to build an AI system capable of understanding a written scenario or emotional context and generating an appropriate Arabic poetic verse that reflects the intended meaning.

Example:

### Input
If someone notices that a close friend has changed toward them

### Output
“The companion is no longer as I once knew him”

---

## Features

- Arabic poetic reasoning
- Scenario-to-poetry generation
- Custom Arabic dataset creation
- Fine-tuning Large Language Models
- Memory-efficient training techniques
- Semantic understanding and text generation

---

## Workflow

1. Extract poetic text from PDF files
2. Convert poems into machine-readable text
3. Build a structured JSON dataset
4. Prepare scenario → poetic verse pairs
5. Fine-tune the language model
6. Evaluate the model on unseen scenarios

---

## Technologies Used

- Python
- Google Colab
- Qwen3-4B-Instruct
- Unsloth
- Hugging Face Transformers
- PyTorch
- TRL
- Gemini API
- Groq API
- JSON

---

## Optimization Techniques

The project applies several optimization methods to reduce memory usage and improve training efficiency:

- LoRA Fine-Tuning
- 4-bit Quantization
- Gradient Checkpointing
- Response-Only Training

---

## Dataset Format

```json
{
  "input": "Scenario or emotional situation",
  "output": "Appropriate Arabic poetic verse"
}
