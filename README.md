# Text Summarizer App

A web-based text summarization application built with FastAPI and Hugging Face Transformers, utilizing the T5 model for generating concise summaries of input text.

## Features

- **Web Interface**: Simple HTML frontend for easy text input and summary display.
- **API Endpoint**: RESTful API for programmatic access to summarization.
- **T5 Model**: Leverages the powerful T5 transformer model for high-quality text summarization.
- **Real-time Processing**: Fast inference with GPU support when available.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/text-summarizer.git
   cd text-summarizer
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Download the model (excluded from repo due to size):
   - Download the T5 model files and place them in `saved_summary_model/` directory.
   - Or modify `app.py` to use a different model from Hugging Face Hub.

## Usage

### Running the Web App

```bash
python -m uvicorn app:app --reload
```

Open your browser to `http://127.0.0.1:8000/` to access the web interface.

### API Usage

Send a POST request to `/summarize/` with JSON payload:

```json
{
  "dialogue": "Your long text here..."
}
```

Example using curl:

```bash
curl -X POST "http://127.0.0.1:8000/summarize/" \
     -H "Content-Type: application/json" \
     -d '{"dialogue": "This is a sample text to summarize."}'
```

## Project Structure

```
text-summarizer/
├── app.py                 # FastAPI application
├── index.html            # Web interface
├── requirements.txt      # Python dependencies
├── .gitignore           # Git ignore rules
├── saved_summary_model/ # Model files (not in repo)
└── README.md            # This file
```

## Model Information

- **Model**: T5-small for summarization
- **Source**: Hugging Face Transformers
- **Note**: Model files are excluded from the repository. Download separately or use model from HF Hub.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT License - see LICENSE file for details.

## Contact

For questions or issues, please open an issue on GitHub.