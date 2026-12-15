# Resume & Job Description Matcher

A Python tool that parses a job description and candidate resumes (`.pdf` and `.docx`) into structured JSON schemas using **Groq** and **Pydantic**, then evaluates, scores, and ranks candidates against the role.

## Features

* **Job Description Extraction (`JobD`):** Extracts role title, required skills, preferred skills, minimum experience, education requirements, and responsibilities.

* **Multi-Format Resume Reader:** Extracts text from `.pdf` files (`pypdf`) and `.docx` paragraphs and tables (`python-docx`).

* **Structured Resume Parsing (`Resume`):** Captures contact information, total years of experience, skills across all sections, work/internship entries (`Experience`), education, projects, and certifications.

* **Candidate Scoring & Ranking (`MatchResult`):** Compares each resume against the parsed job description, assigns a `0–100` match score with detailed reasoning, and outputs the top and lowest-scoring candidates.

## Project Structure

```
resume_parser_project/
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
├── resume_parser.py
├── uv.lock
├── src/
└── resumes/          # Local folder for .pdf and .docx resumes (git-ignored)

```

## Prerequisites

* **Python 3.10+** (uses modern union type hints like `str | None`)

* [**uv**](https://docs.astral.sh/uv/) package and project manager

* A **Groq API key** from the [Groq Console](https://console.groq.com/)

## Setup Guidelines

### 1. Clone the Repository

```
git clone <your-repository-url>
cd resume_parser_project

```

### 2. Install Dependencies with `uv`

If `pyproject.toml` and `uv.lock` are already present in the repository:

```
uv sync

```

If you are setting up the environment from scratch:

```
uv init
uv add python-dotenv groq pydantic pypdf python-docx

```

> **Note:** Make sure `python-docx` is installed rather than the legacy `docx` package (`uv remove docx` if installed by mistake).

### 3. Configure Environment Variables

Create a `.env` file in the root directory of the project:

```
GROQ_API_KEY=your_groq_api_key_here

```

### 4. Prepare Input Resumes

1. Create a `resumes/` directory in the project root (if it does not exist yet).

2. Add one or more candidate resumes in `.pdf` or `.docx` format inside `resumes/`.

## Usage Guidelines

### 1. Customize the Job Description (Optional)

Open `resume_parser.py` and update the `job_description` string with the role description you want to evaluate candidates against. You can also adjust `model` if you want to test a different Groq-hosted model.

### 2. Run the Script

Execute the script using `uv run`:

```
uv run resume_parser.py

```

### 3. What Happens During Execution

1. **Job Description Parsing:** Sends `job_description` to Groq and validates the JSON response into a `JobD` Pydantic object.

2. **Resume Processing:** Loops through every `.pdf` and `.docx` file in `resumes/`, extracts its raw text, and parses it into a `Resume` Pydantic object.

3. **Candidate Evaluation:** Compares each parsed `Resume` against `JobD` to produce a `MatchResult` containing a numerical `score` and structured `details`.

4. **Rate-Limit Pacing:** Waits `5` seconds (`time.sleep(5)`) between API calls to help stay within per-minute rate limits.

5. **Final Ranking Output:** Sorts all evaluated candidates from highest to lowest score and prints the **Top 2** and **Lowest 2** candidates along with their evaluation details.

### Example Output

```
Processing:  alice_resume.pdf

Score:  86.5

Processing:  bob_resume.docx

Score:  64.0
TOP 2 CANDIDATES
Alice Sharma - 86.5 %
{'candidate_name': 'Alice Sharma', 'matching_skills': ['Python', 'AWS', 'SQL'], ...}
Bob Verma - 64.0 %
{'candidate_name': 'Bob Verma', 'matching_skills': ['Python', 'Git'], ...}
LOWEST 2 CANDIDATES
...

```

## Troubleshooting & Notes

* **`ValueError: no API key found!`:** Check that `.env` is in the same directory from which you run the script and that `GROQ_API_KEY` is spelled accurately without extra spaces.

* **`ModuleNotFoundError: No module named 'exceptions'`:** You have the legacy Python 2 `docx` package installed. Run `uv remove docx && uv add python-docx`.

* **Empty Text from PDFs:** `pypdf` extracts embedded text layers; scanned image-only PDFs require OCR before parsing.

* **Adjusting Delays:** If you process many resumes and have higher rate limits, you can lower `time.sleep(5)` in `resume_parser.py`.