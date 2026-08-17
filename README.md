## Financial Fraud Detection -

Data Scientist - Amina Jobarteh

Caishen Bank is an international bank based in New York City. To protect our customers and assets, our corporate mandate directs us to proactively detect and mitigate fraudulent transactions.

This repository contains the architecture, preprocessing scripts, and training pipelines for our MVP fraud detection classifier. Because financial fraud is rare compared to daily banking volume, this system is specifically optimized to handle severe class imbalance without disrupting the user experience of legitimate customers.

### 📁 Directory Structure

```text
├── data/
│   ├── fraud_detection.csv
│   └── cleaned_dataset.csv
├── code/
│   ├── eda.ipynb
│   ├── preprocess.ipynb
│   └── model.ipynb
└── README.md
```

### Write Up

A complete machine learning pipeline was engineered to understand how Caishen Bank can use models to create software that tracks safe and fraudulent transactions. This processing included exploratory data analysis to understand possible relationship between the data, preprocessing to format the data for model training, and creating the model itself to see how accurate it's predictions are.

My initial analytical questions were:

- Is the type of transaction more likely to determine if it's fraud?

- Does a low account balance signal possible fraudulent behaviour? High?

In our explortory data analysis, here's what we found:

- The CASH_OUT and TRANSFER types have the most fraudulent cases with around 4,000. We also see that the least used transaction type is debit and has 100% safe rate. This can tell the bank how to uphold more security measures for their transfer and cashout transactions.

- There are more fraud cases with account balances higher than 1,000 compared to account amounts with lower than 1,000. This could signal that people with higher amounts in their bank account are more susceptible to financial fraud activity. The bank can promote users to have more authentication procedures to reduce the amount of cases.

- The bank has lost billions of dollars with experiencing fraudulent cases. We can use this analysis to understand how to reduce the money lost through these transaction types.

For my model, I used the random search strategy for my hyperparameter to save time on every combination of testing data. The random search method helps me get model results and accuracy through random tests. using optimal hyperparameters such as random search can increase the model's performance in a postive way and make more precise guesses.

Here's what we found on the model:

- Based on the confusion matrix report we received from the model, we the model was able to idenitfy aroun 1.2 million safe transactions that the model identified as safe. However the model identified 31 safe transactions as fraud instead of safe. 344 cases that were fraud were not recognized by our model, but 1,299 cases were caught as fraud successfully.

- We see here 0 stands for the safe cases and 1 stands for the fraud cases. When we look at the fraud cases, we see that the model's ability to guess the cases that were fraud is 98% while the amount of actual fraud cases the model caught was 79% of them. This shows that the model can spot most fraud cases, but can still be improved upon to increase it's accuracy. The safe transactions has a 100% accuracy rate. This could be due to the large amounts of safe transaction data we gave the model, which makes it easier for the model to guess safe transactions.
