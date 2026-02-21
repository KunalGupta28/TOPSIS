TOPSIS – Technique for Order Preference by Similarity to Ideal Solution

A Python implementation of the TOPSIS (Technique for Order Preference by Similarity to Ideal Solution) method for solving multi-criteria decision-making (MCDM) problems.

This project provides:
✅ A Python package
✅ A Command-Line Interface (CLI) tool
✅ CSV-based input/output workflow
✅ Input validation and ranking output

📌 Overview

TOPSIS is a multi-criteria decision analysis method that ranks alternatives based on their distance from:
The Ideal Best Solution
The Ideal Worst Solution
The best alternative is the one closest to the ideal best and farthest from the ideal worst.
This implementation:
Reads input from a CSV file
Applies normalization
Applies weights and impacts
Computes the TOPSIS score
Outputs ranked results to a new CSV file

⚙️ How TOPSIS Works (Algorithm Steps)
Construct the decision matrix
Normalize the matrix
Apply weights
Determine the ideal best and ideal worst
Calculate Euclidean distance
Compute the TOPSIS score
Rank alternatives

Formula:
Score = D⁻ / (D⁺ + D⁻)
Where:
D⁺ = Distance from the ideal best
D⁻ = Distance from the ideal worst

📂 Project Structure
TOPSIS/
│
├── topsis/
│   ├── __init__.py
│   ├── main.py
│   └── topsis.py
│
├── data.csv
├── result.csv
├── setup.py
└── Topsis_.egg-info/

🧰 Requirements
Python ≥ 3.8
pandas
numpy

Install dependencies:
pip install pandas numpy

🚀 Installation
Install locally:
pip install .
This registers the CLI command topsis.

🖥️ Command Line Usage

topsis input.csv weights impacts output.csv
Parameters
Parameter	Description
input.csv	Input decision matrix file
weights	Comma-separated numeric weights
impacts	Comma-separated '+' or '-'
output.csv	Output result file
Example
topsis data.csv 1,1,1,1 +,+,-,+ result.csv

📄 Input File Format
First column: Alternative names (non-numeric)
Remaining columns: Numeric criteria values

Example:
Model,C1,C2,C3,C4
A,250,16,12,5
B,200,20,8,3
C,300,11,16,4

📊 Output File
The output CSV will contain:
Original data
Topsis Score
Rank
A higher score indicates a better alternative.

🧪 Python Usage (Programmatic)
from topsis.topsis import topsis

topsis(
    input_file="data.csv",
    weights=["1", "1", "1", "1"],
    impacts=["+", "+", "-", "+"],
    output_file="result.csv"
)

❗ Input Validation

The implementation validates:
The number of weights equals the number of criteria
The number of impacts equals the number of criteria
Impacts must be '+' or '-'
Criteria columns must be numeric
Descriptive errors are raised if validation fails.

🎯 Key Features

Clean and modular implementation
Lightweight and fast
CLI + Python API support
Works for any number of criteria
Easy integration into larger systems

📈 Applications

Supplier selection
Product comparison
Investment decision-making
Project prioritization
Performance evaluation
Multi-objective optimization problems

🔮 Future Improvements

Add unit testing
Add visualization of ranking results
Add support for Excel (.xlsx) input
Publish to PyPI
Add documentation website
Add normalization method options

👤 Author
Kunal Gupta

⭐ Summary

This project provides a complete and reusable implementation of the TOPSIS algorithm for multi-criteria decision-making with both CLI and programmatic support. It is suitable for academic, research, and real-world decision-making applications.
