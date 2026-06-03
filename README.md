# ML-LAb1 — Lab 0: NumPy, Pandas & Matplotlib

Lab code for **Lab 0: Familiarizing with NumPy, Pandas and Matplotlib**.

## What's included

| File / folder | Description |
|---------------|-------------|
| `Lab_1_Familiarizing_with_Numpy,_Pandas_and_Matplotlib.ipynb` | Original lab notebook (in-class work) |
| `lab0_solutions.py` | Runnable Python script with all 9 question solutions |
| `generate_report.py` | Runs solutions and captures outputs |
| `outputs/results.json` | Captured console output for each question |
| `outputs/plots/` | Line, scatter, bar, and pie charts (Question 9) |
| `requirements.txt` | Python dependencies |

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run the code

```bash
# Run all lab solutions and save outputs
python lab0_solutions.py

# Regenerate outputs and plots
python generate_report.py
```

Or open and run the Jupyter notebook:

```bash
jupyter notebook Lab_1_Familiarizing_with_Numpy,_Pandas_and_Matplotlib.ipynb
```

## GitHub repo

Public repository: **https://github.com/apil-khadka/ML-LAb1**

To push this folder to GitHub:

```bash
cd repo
git init
git add .
git commit -m "Add Lab 0 NumPy, Pandas, and Matplotlib code"
git branch -M main
git remote add origin git@github.com:apil-khadka/ML-LAb1.git
git push -u origin main
```

## Do not upload

Keep these on your local machine only:

- `.venv/` — virtual environment
- `Lab0_Report.docx` — written report (submit separately to instructor)
- `Lab-0_ Familiarizing with Numpy, Pandas and Matplotlib (3).pdf` — assignment handout
