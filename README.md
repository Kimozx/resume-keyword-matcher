# Resume Keyword Matcher

Resume Keyword Matcher is a beginner-friendly Python terminal project that compares a job description against a resume and estimates how well they match based on keywords.

## What It Does

- Accepts a multi-line job description from the terminal
- Accepts a multi-line resume text from the terminal
- Cleans and normalizes both texts
- Extracts top keywords using word frequency
- Compares job keywords against resume keywords
- Shows matching and missing keywords
- Calculates a match percentage
- Saves a detailed report to `resume_keyword_report.txt`

## Tech Stack

- Python (terminal app)
- Standard libraries only:
  - `re`
  - `collections`
  - `datetime`

## How It Works

1. Paste the job description
2. Type `END` on a new line
3. Paste the resume text
4. Type `END` on a new line
5. View results in the terminal
6. Check the saved report file

## Match Formula

The match percentage is calculated as:

`(number of matching keywords / number of job description keywords) * 100`

## Run the Project

From the project folder, run:

```bash
python main.py
```

If `python` is not recognized on Windows, use:

```bash
py main.py
```

## Example Terminal Flow

```text
Resume Keyword Matcher
-------------------------

Paste the job description:
Type END on a new line when finished.
We are looking for a data analyst with Python, SQL, and dashboard skills.
END

Paste the resume text:
Type END on a new line when finished.
Experienced analyst with Python and SQL projects, reporting, and automation.
END
```

## Output You Will See

- Job Description Keywords
- Resume Keywords
- Matching Keywords
- Missing Keywords
- Match Percentage

## Report File

After each run, the app creates:

- `resume_keyword_report.txt`

The report includes:

- Date and time
- Job description keywords
- Resume keywords
- Matching keywords
- Missing keywords
- Match percentage

## Project Structure

```text
resume-keyword-matcher/
|- main.py
|- README.md
```

## Notes

- This project is designed for learning and quick keyword-based screening.
- It does not use advanced NLP or semantic matching.
