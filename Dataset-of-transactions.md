# Problem Statement:
Create a Python program that analyzes a dataset of transactions and identifies suspicious transactions based on anomaly detection techniques. The program should flag transactions that deviate significantly from a user's typical spending pattern.

# Feature:
* Read transaction records from a list of dictionaries.
* Compute the average and standard deviation of each user’s past transactions.
* Flag transactions that exceed a given threshold (e.g., 2 standard deviations from the mean).
* Allow filtering by user and transaction type (e.g., "Online Purchase", "ATM Withdrawal").
* Handle missing or corrupted data

## Input Parameters:
1. transactions (List of Dict): A list containing transaction records with keys: "user_id", "amount", "transaction_type", "timestamp".
2. [
     {"user_id": 101, "amount": 50, "transaction_type": "Online Purchase", "timestamp": "2024-01-01 12:30"},
     {"user_id": 101, "amount": 200, "transaction_type": "Online Purchase", "timestamp": "2024-01-02 14:45"},
     {"user_id": 101, "amount": 5000, "transaction_type": "ATM Withdrawal", "timestamp": "2024-01-03 16:00"},
     {"user_id": 102, "amount": 30, "transaction_type": "Grocery", "timestamp": "2024-01-04 10:15"},
 ]

3. threshold (float): The number of standard deviations above the mean that defines an anomaly (e.g., 2.0).
4. filter_user (int, optional): Filter results for a specific user (default: None, meaning all users).
5. filter_type (str, optional): Filter results for a specific transaction type (default: None, meaning all types).

## Expected Output:
A list of flagged transactions that exceed the anomaly threshold.
Example for threshold=2.0

[
    {"user_id": 101, "amount": 5000, "transaction_type": "ATM Withdrawal", "timestamp": "2024-01-03 16:00"}
]

Explanation: The user's typical spending is between $50 and $200, making the $5000 transaction a clear anomaly.


Rules: Without AI assistsance

