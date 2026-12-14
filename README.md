# ClickML

**Build a predictive model without writing code.** Pick your data, choose the column you want predicted and press Train. ClickML tries the algorithms for you, checks whether the model is only memorising, and gives you something you can use straight away.

**[Try the free demo](https://clickml.mazen-karim-20033.workers.dev)** · no install and no account. It runs entirely in your browser, on sample datasets.

![Building a pipeline on the ClickML canvas](img/flow.jpg)

## Three steps

1. **Pick your data.** A CSV file. The online demo comes with sample datasets.
2. **Pick what to predict.** A yes/no, a category or a number. ClickML works out which.
3. **Press Train.** It compares algorithms, keeps the best and says how far to trust it.

## What is in it

- 37 step types on a drag-and-drop canvas; only what changed runs again
- 31 classification and regression algorithms, with grid, random and halving search
- Train vs test scores, learning curves and plain-language overfitting warnings
- A neural-network studio: 1 to 20 layers, watched epoch by epoch
- Forecasting, clustering, anomaly detection and dimensionality reduction
- Model registry with versions, run history, and a form to use each model
- Server edition with sign-in, teams, schedules and sandboxed Python steps
- Optional LLM help with a local model or your own key

## A tour

### Auto ML: algorithms compared on one leaderboard
![Auto ML leaderboard](img/leaderboard.jpg)

### Lab: data, target, train
![The guided Lab page](img/lab.jpg)

### Train vs test: know whether to believe it
![Evaluation with train and test scores](img/evaluate.jpg)

### Learning curves: see where it starts memorising
![Learning curves](img/curves.jpg)

### NN Studio: design a network and watch it learn
![Neural network studio](img/nn.jpg)

### Use the model
![Prediction form](img/predict.jpg)

### Forecasting
![Forecast with a likely range](img/forecast.jpg)

### Groups and unusual rows
![Clustering](img/cluster.jpg)

### Charts that explain themselves
![Charts](img/charts.jpg)

### Datasets
![Dataset overview](img/datasets.jpg)

### Templates
![Ready-made templates](img/templates.jpg)

## How it is built

Python, FastAPI, pandas, scikit-learn, XGBoost and LightGBM on the back; React, TypeScript and React Flow on the front. A flow is plain JSON and every step is one Python class in a registry, so adding a step needs no change to the runner, the API or the interface. The free edition runs the backend inside the page with Pyodide and is served by Cloudflare. 424 backend and 82 frontend automated tests.

## Limits

The first visit downloads about 35 MB. The public demo works with sample datasets only; uploading your own is turned off there. It is held in the tab's memory and clears when you close it. "Easy and fast" is what it is designed for; I have not run a user study or timed it against other tools.

## Source code

This page is a showcase; the source code is not published. © Mazen Karim. All rights reserved, including the screenshots.
