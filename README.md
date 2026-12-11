# Redington Immunisation

## Overview

This project explores **Redington immunisation**, an actuarial technique used to protect an investment portfolio against changes in interest rates by matching the present value and sensitivity of assets and liabilities.

Using Python, I model an asset portfolio against a future liability and investigate how changes in the annual effective interest rate affect their present values.

## Objectives

The project aims to:
- Apply the Redington immunisation conditions to an asset and liability portfolio.
- Match the present value of assets and liabilities at a reference interest rate of 5%.
- Calculate the first and second derivatives of the surplus function to assess interest rate sensitivity.
- Use graphical analysis to illustrate the relationship between interest rates, asset values and liability values.
- Demonstrate how a positive second derivative provides local protection against small interest rate changes.

## Methodology

The portfolio consists of two asset payments, occurring at times 1 and 3, which are structured to match a liability payment at time 2.

Python is used to:
1. Define the asset and liability present value functions.
2. Calculate the surplus function as the difference between asset and liability values.
3. Derive and implement the first and second derivatives of the surplus function.
4. Evaluate the Redington conditions at the 5% reference interest rate.
5. Generate visualisations showing present values across a range of interest rates and the surplus around the reference rate.

## Results

At the 5% reference interest rate, the model produces the following results:

| Measure | Result |
|---|---:|
| Asset present value | 90.70295 |
| Liability present value | 90.70295 |
| Surplus | 0 |
| First derivative of surplus | 0 |
| Second derivative of surplus | 82.27025 |

These results satisfy the three Redington immunisation conditions: equal present values, equal first-order sensitivity and a positive second derivative of surplus.

The visualisations further demonstrate how the portfolio's surplus behaves when interest rates move away from the reference rate.

## Technologies

- **Python** – mathematical modelling and calculations
- **NumPy** – numerical computations
- **Matplotlib** – data visualisation

## How to Run

The notebook can be opened directly in Google Colab using the link below:

[Open Redington Immunisation Notebook in Google Colab](https://colab.research.google.com/github/PaigeLaybourn-Morris/Redington-Immunisation/blob/main/RedingtonImmunisation.ipynb)

No additional datasets are required.

## Skills Demonstrated

- Actuarial mathematics and financial modelling
- Present value calculations and interest rate sensitivity
- Differentiation and mathematical analysis
- Python programming
- Numerical computation and data visualisation
