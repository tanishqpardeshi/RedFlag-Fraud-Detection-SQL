About the Project
This project simulates the data science and analytics backend of a transactional banking system. Modern financial institutions process millions of transactions daily, making manual fraud detection impossible. To solve this, I engineered a suite of 12 heuristic detection algorithms using advanced SQL to identify the mathematical signatures of financial crime.

Moving beyond basic aggregate reporting, this repository focuses on behavioral anomaly detection. By leveraging Common Table Expressions (CTEs) and Window Functions, the queries establish historical baselines for individual users and flag deviations in real-time. The project covers a wide spectrum of threat vectors, including:

Anti-Money Laundering (AML): Identifying "smurfing" or structuring schemes designed to bypass regulatory KYC thresholds.

Syndicate Activity: Detecting merchant collusion where a small cluster of users artificially inflates transaction volumes.

Account Takeovers (ATO): Flagging dormant-then-active accounts, massive velocity spikes, and geographically impossible transaction sequences.


# RedFlag: Banking Fraud & Money Laundering Detection 🚩

## Overview
This project simulates a real-world Anti-Money Laundering (AML) and fraud detection environment. Using a synthetic dataset of banking transactions, I engineered 12 specific SQL queries to detect malicious behaviors ranging from basic policy abuse to complex account takeovers. 

## Key Skills Demonstrated
* **Advanced SQL:** Common Table Expressions (CTEs), Window Functions (`LAG()`, `ROW_NUMBER()`, `COUNT() OVER()`), and dynamic aggregations.
* **Anomaly Detection:** Establishing historical baselines for users and flagging standard deviation spikes mathematically.
* **Time-Series Analysis:** Calculating time deltas between geographical locations to prove physical impossibility.

## Highlighted Fraud Patterns Detected
1. **Structuring (Smurfing):** Identified users deliberately sizing transactions at exactly ₹9,999.00 to bypass the ₹10,000 regulatory KYC reporting threshold.
2. **Account Takeover (ATO) via Velocity Spikes:** Built baseline averages for user transaction volume and flagged accounts spiking over 5x their historical norm.
3. **Geographic Impossibility:** Used `LAG()` window functions to track consecutive transactions and flagged users transacting in different cities under 60 minutes apart.
4. **Merchant Collusion:** Leveraged `ROW_NUMBER()` to identify merchants where the top 5 spenders accounted for over 60% of the total business volume.

## Tech Stack
* **Database:** MySQL
* **Techniques:** Data Manipulation, Filtering, Aggregation, Subqueries, Self-Joins.

## How to Review the Code
Navigate to the `SQL_Queries` folder to view the exact logic used to isolate each of the 12 fraud signatures.
