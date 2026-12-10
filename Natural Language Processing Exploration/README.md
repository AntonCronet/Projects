# PDF Thesis Analyzer

A Python notebook that extracts the text from a PDF (here, my Master's thesis) and analyzes it: word frequencies, a word cloud, sentiment analysis and an automatic summary.

## What it does

1. **Text extraction:** reads `Master_Thesis.pdf` with `pdfminer.six` and previews the first 80 characters.
2. **Preprocessing:** removes characters other than letters and hyphens, lowercases the text, removes English stopwords, and keeps only alphabetic words of 4 or more characters.
3. **Word frequency:** prints the 10 most common words.
4. **Word cloud:** displays a visualization of the filtered words.
5. **Sentiment analysis:** reports polarity (-1 to 1) and subjectivity (0 to 1) of the raw text using TextBlob.
6. **Hugging Face login:** opens a login prompt in the notebook.
7. **GPU check:** lists the available CUDA devices.
8. **Summarization:** splits the text into chunks of up to 1,000 characters and summarizes each with `sshleifer/distilbart-cnn-12-6`.
9. **Export:** prints the combined summary and saves the chunk summaries to `summary_output.txt`.

## Requirements

- Python 3 with Jupyter Notebook, JupyterLab or Google Colab
- An NVIDIA GPU with CUDA (see [Running without a GPU](#running-without-a-gpu))
- An internet connection on the first run, to download the stopwords and the model

## Installation

```bash
pip install pdfminer.six nltk wordcloud matplotlib textblob huggingface_hub "transformers<5" torch ipywidgets
```

`transformers<5` is required because version 5 removed the `"summarization"` pipeline used here.

For GPU support, you may need a CUDA-specific PyTorch build. See the selector at [pytorch.org](https://pytorch.org/get-started/locally/).

## Usage

1. Place your PDF in the same folder as the notebook and change the filename in the first cell.
2. Run the cells in order.

## Output

| Output | Location |
|---|---|
| Text preview, sample words, top 10 words | Notebook |
| Word cloud | Notebook |
| Sentiment scores | Notebook |
| Combined summary | Notebook |
| Chunk summaries, separated by blank lines | `summary_output.txt` |

## Configuration

| Setting | Default | Description |
|---|---|---|
| PDF filename | `Master_Thesis.pdf` | Input document |
| Chunk size | `1000` | Maximum characters per chunk |
| `max_length` | `100` | Maximum length of each chunk summary, in tokens |
| Model | `sshleifer/distilbart-cnn-12-6` | Summarization model |
| Word cloud size | `800 x 400` | Image dimensions in pixels |

## Running without a GPU

The code assumes a GPU. On a CPU-only machine:

- Skip the GPU check cell, because `torch.cuda.current_device()` raises an error without CUDA.
- Replace `device="cuda"` with:

```python
device="cuda" if torch.cuda.is_available() else "cpu"
```

Summarization will be much slower on a CPU.

