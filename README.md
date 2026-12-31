# Text Summarizer using HuggingFace Transformer

A web app that summarizes conversations using a `t5-small` model fine-tuned on the SAMSum dataset. The backend is built with FastAPI, and the interface is a single HTML page.

## Features

- Summarizes dialogues through a simple web page
- REST API endpoint for summarization
- Basic text cleaning (removes HTML tags and extra whitespace)
- Uses Apple MPS or an NVIDIA GPU when available, otherwise the CPU

## Model and Training

- **Base model:** `t5-small`
- **Dataset:** SAMSum
- **Epochs (latest training run):** 10
- **Final validation loss:** 0.319407

| Epoch | Training Loss | Validation Loss |
| :---: | :-----------: | :-------------: |
|   1   |   0.392691   |    0.347126    |
|   2   |   0.370604   |    0.333874    |
|   3   |   0.347105   |    0.328545    |
|   4   |   0.349782   |    0.325201    |
|   5   |   0.343713   |    0.322712    |
|   6   |   0.340638   |    0.321329    |
|   7   |   0.329936   |    0.320752    |
|   8   |   0.327199   |    0.319932    |
|   9   |   0.323829   |    0.319837    |
|  10  |   0.326574   |    0.319407    |

## Project Structure

```
.
├── .gitignore
├── app.py        # FastAPI app and summarization logic
├── index.html    # Web interface
└── README.md
```

The training notebook and the trained model are not included in this repository.

## Setup

This project was built with **Python 3.11.18**.

1. Clone the repository:

   ```bash
   git clone https://github.com/swagat017/Text-Summarizer-using-HuggingFace-Transformer.git
   cd Text-Summarizer-using-HuggingFace-Transformer
   ```
2. Install the dependencies:

   ```bash
   pip install fastapi uvicorn transformers torch sentencepiece jinja2
   ```
3. Add the model. The app loads the model and tokenizer from a folder named `saved_summary_model` in the project root. Since it is not included here, you need to fine-tune `t5-small` on SAMSum and save both to that folder:

   ```python
   model.save_pretrained("./saved_summary_model")
   tokenizer.save_pretrained("./saved_summary_model")
   ```

## Usage

Start the server from the project root:

```bash
uvicorn app:app --reload
```

Open http://127.0.0.1:8000, paste a conversation and click **Summarize**.

### API

`POST /summarize`

Request:

```json
{
  "dialogue": "Reporter: What does your new app do?\nCEO: It helps students plan their study time."
}
```

Response:

```json
{
  "summary": "..."
}
```

Interactive API documentation is available at http://127.0.0.1:8000/doc

# Text Summarizer using HuggingFace Transformer

A web app that summarizes conversations using a `t5-small` model fine-tuned on the SAMSum dataset. The backend is built with FastAPI, and the interface is a single HTML page.

## Features

- Summarizes dialogues through a simple web page
- REST API endpoint for summarization
- Basic text cleaning (removes HTML tags and extra whitespace)
- Uses Apple MPS or an NVIDIA GPU when available, otherwise the CPU

## Model and Training

- **Base model:** `t5-small`
- **Dataset:** SAMSum
- **Epochs:** 6

| Epoch | Training Loss | Validation Loss |
| :---: | :-----------: | :-------------: |
|   1   |   4.045823   |    0.389497    |
|   2   |   0.407497   |    0.366057    |
|   3   |   0.382742   |    0.359376    |
|   4   |   0.371166   |    0.357243    |
|   5   |   0.364134   |    0.354433    |
|   6   |   0.360571   |    0.354048    |

## Project Structure

```
.
├── .gitignore
├── app.py        # FastAPI app and summarization logic
├── index.html    # Web interface
└── README.md
```

The training notebook and the trained model are not included in this repository.

## Setup

This project was built with **Python 3.11.18**.

1. Clone the repository:

   ```bash
   git clone https://github.com/swagat017/Text-Summarizer-using-HuggingFace-Transformer.git
   cd Text-Summarizer-using-HuggingFace-Transformer
   ```
2. Install the dependencies:

   ```bash
   pip install fastapi uvicorn transformers torch sentencepiece jinja2
   ```
3. Add the model. The app loads the model and tokenizer from a folder named `saved_summary_model` in the project root. Since it is not included here, you need to fine-tune `t5-small` on SAMSum and save both to that folder:

   ```python
   model.save_pretrained("./saved_summary_model")
   tokenizer.save_pretrained("./saved_summary_model")
   ```

## Usage

Start the server from the project root:

```bash
uvicorn app:app --reload
```

Open http://127.0.0.1:8000, paste a conversation and click **Summarize**.

### API

`POST /summarize`

Request:

```json
{
  "dialogue": "Reporter: What does your new app do?\nCEO: It helps students plan their study time."
}
```

Response:

```json
{
  "summary": "..."
}
```

Interactive API documentation is available at http://127.0.0.1:8000/docs.
