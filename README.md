# Sarcastic AI

An interactive Jupyter Notebook project that uses Groq to generate sarcastic, context-aware chatbot replies inside a simple notebook UI.

## Description

This project shows how to connect a Jupyter Notebook to the Groq API and build a small interactive chatbot using `ipywidgets`. The notebook accepts user questions, sends them to Groq, and displays short sarcastic responses with a playful, rude tone.

The AI is configured to answer in a sarcastic style, often joking about the prompt, using blunt humor and a bit of attitude. You can also change the way the AI behaves by editing the prompt in the notebook — for example, to make it more polite, more helpful, or more formal.

## Features

- **AI-Powered Sarcastic Replies**: Uses the Groq API to generate short, sarcastic chatbot responses
- **Interactive Notebook UI**: Uses `ipywidgets` for text input, a button, and result display
- **Prompt-Controlled Behavior**: The chatbot's tone and behavior can be changed by editing the prompt sent to Groq
- **Environment-Based API Key Loading**: Loads `GROQ_API_KEY` from a `.env` file with `python-dotenv`
- **Notebook-Driven Execution**: Everything runs inside `sarcastic-ai.ipynb` with clear, executable cells

## Project Structure

```
sarcastic-ai/
├── sarcastic-ai.ipynb   # Main notebook with the interactive chatbot logic
├── requirements.txt     # Python dependencies
├── README.md            # Project documentation
├── .env                 # Local environment variables (not committed)
├── .gitignore           # Excludes .env and .venv
└── .venv/               # Local Python virtual environment
```

### File Descriptions

- **sarcastic-ai.ipynb**: Main notebook containing imports, API setup, UI widgets, and the Groq completion call
- **requirements.txt**: Python package dependencies required to run the notebook
- **.gitignore**: Git ignore rules to keep local and sensitive files out of source control
- **.venv/**: Local virtual environment directory created for this project

## Prerequisites

- Python 3.7+
- A valid Groq API key
- Jupyter Notebook installed in the virtual environment

## Getting Started

1. Activate the virtual environment:
   - PowerShell: `.\.venv\Scripts\Activate.ps1`
   - Command Prompt: `.\.venv\Scripts\activate.bat`

2. Install dependencies:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

3. Configure the API key:

Create a `.env` file in the project root and add:

```env
GROQ_API_KEY=your_groq_api_key_here
```

4. Open the notebook:

```powershell
jupyter notebook
```

5. Open `sarcastic-ai.ipynb` and run the cells in order.

## Usage

- Enter a prompt in the notebook text input box
- Click the button to send the prompt to Groq
- The notebook displays the AI's sarcastic response in the output area
- The response is rendered in a styled HTML output block for better readability

## Dependencies

Main libraries used in this project:

- `groq`
- `python-dotenv`
- `ipywidgets`
- `jupyter`

See `requirements.txt` for the complete installed package list.

## Project Setup Details

### Virtual Environment
- **Location**: `.venv/`
- **Purpose**: Contains Python and installed packages for this project
- **Status**: Local to this project and excluded from version control

### Environment Variables
- **File**: `.env`
- **Required key**: `GROQ_API_KEY`
- **Security**: Keep `.env` private and do not commit it

### Git Ignore
- **Excludes**:
  - `.env`
  - `.venv/`

## Notes

- This notebook is a local prototype for experimenting with Groq
- The AI is deliberately sarcastic and may return blunt or rude responses
- Do not share your API key or commit `.env` to source control
