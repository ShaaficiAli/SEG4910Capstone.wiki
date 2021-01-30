Welcome to the SEG4910Capstone wiki!
 

Our project aims to analyse DNS traffic using Machine Learning to identify and prevent DNS exfiltration.  

# Team members and their roles 

Shaafici Ali (Project Manager, Architect) 

Sebastian Tarnauceanu (QA Manager, Lead Developer) 

Botrel Kouam (QA Manager, Lead Developer) 

Filip Bosnjak (Build Manager, Business Analyst) 

# Objectives (benefit to customer, key things to accomplish, criteria for success) 

## Benefit to customer 

The objective of this project is to give the customer Miguel Garzon a working Machine learning model for detecting when a malicious actor is using DNS tunneling on a system. 

## Key things to accomplish: 

1.Build dataset for creating the model. 

2.Creating a series of models  

3. Choose the best model based on evaluation metrics 

## Criteria: 

Our evaluation metrics for the accuracy, precision, recall, f_score, and roc_auc of the model. We will be creating a series of models and selecting the best one for submission. 

# Expected/anticipated architecture 

Database warehousing: 

PostgreSQL, pgadmin4 

Machine learning models: 

Python(jupyter notebook) 

Version Control: 

GitHub 

Data collection: 

DNSExfiltrator, TCPDump, Wireshark 

Anticipated risks (engineering challenges, etc.) 

Overtraining the model to our created dataset (high accuracy with training data low accuracy with real world data) 

Creating unrealistic data (too homogenous) 

# Tasks

## Data collection

Setting up server on aws (Shaafici Ali) 

Registering domain (Shaafici Ali) 

Setting ns records to dnsexfiltration (Shaafici Ali) 

Getting dnsexfiltration server to run on aws (Shaafici Ali) 

Generate benign queries using list of most popular websites  

Generate malicious queries using DNS exfiltrate on our personal server 

Label benign and malicious query data and combine them into one document for training 

Choose appropriate database and store labelled data 

## Model building

K-NN (Filip)	 

Random Forest (Filip) 

SVM (Botrel) 

Gradient Boost Tree (Shaafici Ali) 

Logistic Regression (Sebastian) 

Optimize each machine learning model(team effort) 

## Deployment

TBD

# Legal and social issues. 

We will not be able yet to know how our model works with real data for the customer 

Try to have best accuracy model but not 100 percent  

 

# Initial plans for first release, tool setup, etc. 
Setting up DNSExfiltration tool, TCPDump and machine learning libraries to be used by 1/25/2021
Start building first model by 1/26/2021