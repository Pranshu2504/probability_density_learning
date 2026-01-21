# Learning Probability Density Function

This repository contains the implementation for Assignment-1 on learning a probability density function using a non-linear transformation.

## Dataset
- Feature used: NO₂ (Nitrogen Dioxide)
- Source: https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data

## Implementation Logic
1. NO₂ values are taken as the input variable `x`.
2. Each value is transformed into `z` using a roll-number-dependent non-linear function:
   z = x + aᵣ sin(bᵣ x)
3. A probability density function of the form  
   p̂(z) = c · exp(−λ(z − μ)²)  
   is fitted to the transformed data.
4. The parameters λ, μ, and c are estimated using numerical curve fitting.
5. The learned density is compared with the data distribution using a plot.

## Files
- `notebook.ipynb` – complete implementation
- `src/` – transformation and parameter estimation code

## How to Run
Open `notebook.ipynb` and execute all cells sequentially.

## Note
This repository is created for academic submission.
