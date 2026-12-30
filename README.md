# Resume Parser and Candidate Ranking

This Python project extracts structured information from PDF and DOCX resumes and compares candidates against a software engineering job description using the Groq API. It evaluates skills, experience, education, and other resume details, then prints the two strongest and two weakest candidates.

The project uses:

- Groq for AI-powered resume parsing and candidate matching
- Pydantic for structured response validation
- PyPDF for PDF text extraction
- python-docx for DOCX text extraction
- python-dotenv for loading the Groq API key

## Project Structure

```text
Resume_Project/
|-- resume_parser.py
|-- resumes/
|   |-- candidate-one.pdf
|   `-- candidate-two.docx
|-- pyproject.toml
|-- uv.lock
|-- .env
`-- README.md
```

Only PDF and DOCX files inside the `resumes` folder are processed.

## Requirements

- macOS, Linux, or Windows
- Python 3.11 or newer
- A Groq API key
- Internet access
- `uv` package manager, recommended

## 1. Install uv

Check whether `uv` is already installed:

```bash
uv --version
```

Install it if needed.

### macOS or Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Restart the terminal or run:

```bash
source ~/.local/bin/env
```

### Windows

Run this command in PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 2. Clone or Open the Project

Clone the repository and enter the project folder:

```bash
git clone <your-github-repository-url>
cd Resume_Project
```

Or open the `Resume_Project` folder in your terminal.

## 3. Install the Project Dependencies

This project is configured with `pyproject.toml`. Install all required packages with:

```bash
uv sync
```

The main dependencies are:

- `groq`
- `pydantic`
- `python-dotenv`
- `pypdf`
- `python-docx`

## 4. Configure the Groq API Key

Create a file named `.env` in the project root:

```bash
touch .env
```

Add this line to `.env`:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Do not commit the `.env` file or share your API key publicly. The file is excluded through `.gitignore`.

You can create the API key from the Groq Console.

## 5. Add Resume Files

Create or confirm the `resumes` folder in the project root:

```bash
mkdir -p resumes
```

Copy PDF or DOCX resumes into it:

```text
resumes/
|-- Ashish Resume.pdf
|-- Priyanshu Resume.docx
`-- Anshit Resume.pdf
```

The script does not process other file formats.

## 6. Run the Script

Recommended command:

```bash
uv run python resume_parser.py
```

Alternatively, activate the virtual environment and run the script directly.

### macOS or Linux

```bash
source .venv/bin/activate
python resume_parser.py
```

### Windows

```powershell
.venv\Scripts\activate
python resume_parser.py
```

Run the script from the `Resume_Project` folder because it uses the relative `resumes` folder path.

## Example Output

The script prints the job qualification summary, each candidate's score, and the top and weakest candidates:

```text
3.0
["Bachelor's degree in Computer Science or equivalent"]

Processing:  candidate-one.pdf
Score: 32.0

Top 2 Candidates
Candidate Name - 32.0 %
{'matching_skills': [...], 'missing_important_skills': [...]}
```

## Troubleshooting

### Missing Groq API key

If this error appears:

```text
ValueError: GROQ_API_KEY environment variable is not set.
```

Check that:

- `.env` exists in the project root
- The key is written as `GROQ_API_KEY=...`
- The key does not contain quotes or extra spaces
- You run the script from the project folder

### Resumes folder not found

Create the folder:

```bash
mkdir -p resumes
```

Then place at least one PDF or DOCX resume inside it.

### No text extracted from a resume

Scanned PDF files may contain no selectable text. Convert them to searchable PDFs or add a text-based PDF or DOCX copy.

### Package installation issues

Recreate the environment and dependencies:

```bash
rm -rf .venv
uv sync
```

On Windows, remove `.venv` using File Explorer or PowerShell, then run `uv sync`.