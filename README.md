# LexiMate – AI-Powered Vocabulary Assistant

LexiMate is an AI-powered vocabulary assistant built to help users understand unfamiliar English words through clear, simple, and easy-to-understand explanations.

The project uses **Qwen2.5-0.5B-Instruct**, fine-tuned with **LoRA (Low-Rank Adaptation)** to adapt the model for vocabulary-definition tasks.

## Project Highlights

- Fine-tuned a small language model for English vocabulary understanding.
- Used Supervised Fine-Tuning (SFT) with a conversational chat template.
- Applied LoRA to reduce the number of trainable parameters.
- Processed and cleaned a dataset containing more than 466K vocabulary entries.
- Evaluated model performance using validation and test loss.

## Model & Technologies

| Component | Technology |
|---|---|
| Base Model | Qwen2.5-0.5B-Instruct |
| Fine-Tuning | LoRA |
| Fine-Tuning Approach | Supervised Fine-Tuning (SFT) |
| Deep Learning Framework | PyTorch |
| Model Framework | Hugging Face Transformers |
| Parameter-Efficient Fine-Tuning | PEFT |
| Development Environment | Google Colab |

## Dataset

The project uses an English words and definitions dataset.

| Dataset Stage | Number of Entries |
|---|---:|
| Original Dataset | 466,670 |
| Cleaned Dataset | 466,357 |
| Training Set | 373,085 |
| Validation Set | 46,636 |
| Test Set | 46,636 |

**Data preprocessing included:**
- Removing entries with empty definitions.
- Cleaning and preparing vocabulary data.
- Splitting the dataset into training, validation, and test sets.
- Preparing conversational training examples using the model's chat template.

## Fine-Tuning Process

The model was fine-tuned using the following workflow:

1. **Dataset Preparation:** Cleaned and prepared the vocabulary dataset.
2. **Tokenization:** Converted training examples into tokens using the Qwen tokenizer.
3. **Chat Template:** Formatted examples for conversational supervised fine-tuning.
4. **LoRA Configuration:** Applied Low-Rank Adaptation to selected model layers.
5. **Model Training:** Fine-tuned the model using PyTorch and Hugging Face Transformers.
6. **Evaluation:** Monitored validation loss and evaluated the trained model using the test dataset.

## Training Configuration & Results

| Metric | Result |
|---|---:|
| Base Model Parameters | ~494 million |
| Trainable LoRA Parameters | ~4.4 million |
| Percentage of Trainable Parameters | ~0.88% |
| Training Epochs | 1 |
| Training Samples | 373,085 |
| Test Loss | ~1.034 |
| GPU | NVIDIA L4 |

LoRA enabled efficient fine-tuning by training only a small portion of the model's parameters instead of updating the entire model.

*Note: Test loss measures the model's prediction error; it is not an accuracy percentage.*

## Project Structure

```text
LexiMate/
│
├── notebooks/
│   └── LexiMate_LLM_Fine_Tuning.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Explore the Project

The complete model fine-tuning workflow is available in the Jupyter notebook.

1. Open the notebook inside the `notebooks/` directory.
2. Review the dataset preparation and preprocessing steps.
3. Explore the tokenizer and chat-template implementation.
4. Review the LoRA configuration and training process.
5. Examine the model evaluation results.

## Future Improvements

- Improve the quality and consistency of vocabulary explanations.
- Add example sentences and word usage information.
- Build an interactive interface for users.
- Explore Retrieval-Augmented Generation (RAG) for vocabulary retrieval.

## Author

**Mohan Kannan**

- GitHub: [MOHANK-07](https://github.com/MOHANK-07)
- LinkedIn: [Mohan Kannan](https://linkedin.com/in/mohan-k-b41145414)

---

*Built as a hands-on Generative AI and Large Language Model fine-tuning project.*
