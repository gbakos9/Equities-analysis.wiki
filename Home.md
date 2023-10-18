**Welcome to the Equities-analysis wiki!**

This project aims to identify the top-performing stocks. Based on the top-performing stocks we will do an analysis to evaluate whether it is worth buying or selling. Before anything is concluded the data will have to be cleaned to make sure we have the data we need.

The data used was taken from Kaggle;  Since I did not want to download the data files, I had to connect my Google collab with Kaggle via APIS. T**he following code** allows you to set the environment to ensure  Kaggle API can find your configuration file and authenticate your access to Kaggle datasets.

import os
os.environ['KAGGLE_CONFIG_DIR'] = '/content'

**Here's what each line of the code does:**

import os: This line imports the Python os module, which provides a way to interact with the operating system, including setting environment variables.

os.environ['KAGGLE_CONFIG_DIR'] = '/content': This line sets the KAGGLE_CONFIG_DIR environment variable to the path /content. In the context of Google Colab, this means that Kaggle will look for its configuration files (usually kaggle.json, which contains your API credentials) in the /content directory.

**Code:**
!kaggle datasets download -d dgawlik/nyse -  Command using Kaggle API to download dataset from kaggle.

Since the files were on zip file, I had to unzip them into csv files.  **Code :**!unzip \*nyse.zip




