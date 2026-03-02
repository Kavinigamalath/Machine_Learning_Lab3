# Linear Regression Lab (Octave/MATLAB)

This lab is the classic single-variable linear regression exercise from Andrew Ng's ML course. It walks through plotting a dataset, fitting a regression line with batch gradient descent, and visualizing the cost surface.

## Contents
- [ex1.m](ex1.m) — main driver script that loads data, runs gradient descent, plots the fit, and visualizes the cost surface.
- [plotData.m](plotData.m) — plots training data (population vs. profit).
- [computeCost.m](computeCost.m) — computes the mean-squared-error cost for linear regression.
- [gradientDescent.m](gradientDescent.m) — performs batch gradient descent updates and records cost history.
- [ex1data1.txt](ex1data1.txt) — sample training data (population, profit).
- [Salary_Data.csv](Salary_Data.csv) — extra dataset (not used by ex1.m but useful for experimentation).
- [Linear_regression_ex1.ipynb](Linear_regression_ex1.ipynb) — optional Jupyter notebook version of the exercise.

## Prerequisites
- Octave (recommended) or MATLAB installed and on your PATH.
- Plotting support (comes with standard Octave/MATLAB installs).

## Quickstart (Octave)
1) Open a terminal in this folder.
2) Run `octave --persist ex1.m` (or open ex1.m in MATLAB and press Run).
3) Follow the prompts; figures will pop up for the scatter plot, fitted line, and cost surface/contours.

## What the main script does
- Loads population/profit data from [ex1data1.txt](ex1data1.txt).
- Calls [plotData.m](plotData.m) to visualize the raw points.
- Sets hyperparameters `alpha` and `iterations`, initializes `theta`, and runs [gradientDescent.m](gradientDescent.m).
- Prints the learned `theta` and predicts profits for populations of 35,000 and 70,000.
- Builds and plots the cost surface using [computeCost.m](computeCost.m) for different `theta` values.

## Tuning tips
- Learning rate: adjust `alpha` in [ex1.m](ex1.m); `0.01` with `10000` iterations works for the provided data.
- Iterations: increase `iterations` if convergence is slow; watch `J_history` to ensure the cost decreases.
- Feature scaling: not needed for the single-feature dataset, but required for multi-feature extensions.

## Reusing the functions
- Cost: `J = computeCost(X, y, theta);`
- Gradient descent (single feature): `[theta, J_history] = gradientDescent(X, y, theta, alpha, num_iters);`

## Notebook option
Open [Linear_regression_ex1.ipynb](Linear_regression_ex1.ipynb) in Jupyter/VS Code to run the steps interactively. Ensure the kernel has Octave (with an Octave kernel) or translate the code to Python/NumPy first.

## Troubleshooting
- If figures do not appear, start Octave with `--persist` or enable graphics in your environment.
- If convergence diverges, lower `alpha`. If it is too slow, raise `alpha` slightly while ensuring the cost still decreases.
