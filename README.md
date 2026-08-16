# Stock_Market_Prediction

Disclaimer: THIS IS NOT FINANTIAL ADVICE !!

AAPL Stock Price Prediction with LSTM

This project uses a PyTorch LSTM model to predict AAPL stock closing prices. It pulls historical price data straight from Yahoo Finance using the yfinance library, scales the data, breaks it into 30 day sequences, and trains a two layer LSTM network to predict the next closing price in the sequence. Once training is done the notebook shows the RMSE for both the training and test sets and plots the actual price against the predicted price along with the prediction error over time.

What You Need Before Running This

You need Python 3.10 or newer installed on your machine along with Jupyter Notebook or JupyterLab so you can actually open and run the .ipynb file. You also need an internet connection every time you run the notebook since it downloads fresh stock data from Yahoo Finance rather than using a saved file.

Required Packages

Open a terminal or command prompt and run the following command to install everything the notebook needs.

pip install numpy pandas yfinance matplotlib torch scikit-learn

If you are on a machine with an NVIDIA GPU and want faster training you can install the CUDA enabled version of PyTorch instead of the default one. Head to pytorch.org and use their install selector tool to get the correct command for your system and CUDA version. The notebook automatically checks for a GPU and uses it if one is available, otherwise it falls back to your CPU without any extra setup needed.

How to Run It

Once the packages are installed, open a terminal in the folder containing Main.ipynb and run the command below to launch Jupyter.

jupyter notebook

This opens Jupyter in your browser. Click on Main.ipynb to open it, then run each cell in order from top to bottom, either by clicking through them one at a time or by selecting Run All from the menu. The notebook downloads AAPL data starting from January 2020 through the current date by default, trains the LSTM for 200 epochs, and prints the loss every 25 epochs so you can watch it progress. At the end you will see a plot comparing the actual stock price to the model's predicted price along with an error plot underneath it.

Changing the Stock Ticker

If you want to predict a different stock instead of Apple, just change the ticker variable near the top of the notebook to whatever symbol you want, like MSFT or TSLA, then rerun all the cells.

A Quick Note on Accuracy

This is a fairly simple LSTM setup meant for learning purposes, not for making real investment decisions. Stock prices are influenced by way more factors than just their own recent price history, so treat the predictions as a demonstration of how sequence models work rather than actual financial advice.
