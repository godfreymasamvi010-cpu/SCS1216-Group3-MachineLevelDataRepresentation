Three datasets have been recommended below:

## 1. Bank Transactions Dataset

- **Link** : https://data.mendeley.com/datasets/dnxtg6n4rv/1
- **Year** : Published 14 January 2026
- **Licence** : CC BY 4.0
- **Columns available**: Transaction date, Transaction type, Transaction Description, Debit amount, Category.
- **Where it came from**: This is the MoneyData dataset, which consists of anonymised retail bank statements from the UK that were gathered and examined by University of Nottingham researchers. Over 6,500 entries with transaction date, type, description, debit/credit amount, and remaining account balance are included in this open bank dataset, which covers seven years of retail transactions (beginning in July 2015). 

## 2. Transaction Records Dataset from a Digital Payment System

- **Link** : https://zenodo.org/records/17092322
- **Year** : Published 10 September 2025
- **Licence** : CC BY 4.0
- **Columns available**: currency, paying at, status, category, journal type.
- **Where it came from**: Curated in 2025 by researchers M. Jamil and A. F. L. Mahmudi from a working digital payment and e-wallet system 

## 3. A Production-Collected Online Banking Fraud Detection Dataset

- **Link** : https://zenodo.org/records/20030065
- **Year** : Published 4 May 2026
- **Licence** : CC BY 4.0
- **Columns available**: time_value, amount, timestamp
- **Where it came from**: Collected between  January 1 and January 31, 2026  from a live production online banking monitoring system by H. H. Fatah and Z. N. Rashid (associated with Sulaimani Polytechnic University in Iraq).

## Recommendation & Justification

**Recommended choice**: **Dataset 1 - Bank Transactions Dataset (MoneyData)**

**Best fit for POSB** : Since POSB is a savings/retail bank and MoneyData is derived from actual retail bank statements that include account balances and debit/credit amounts. This makes it simple to verify when values exceed a particular bit width and convert amounts into signed numbers (positive for credits, negative for debits). 

**Clear 21+ and open licence** : Published in 2026 under CC BY 4.0 using actual, non-simulated data. 

**Comparison to Dataset 2 and Dataset 3** : Dataset 2 is an e-wallet payment log rather than a retail bank account statement, whereas Dataset 3 is huge and heavily concentrated on fraud-monitoring data.

**An honest statement about the data** : It represents general retail bank transactions rather than Zimbabwe-specific POSB accounts, local currencies, or local payment patterns because it originates from UK retail accounts rather than Zimbabwe. 

## Citations

1. Fatah, H.H. and Rashed, Z.N. (2026) “A Production-Collected Online Banking Fraud Detection Dataset from a Live Cloud-Based Deep Learning System”. Zenodo. Available at: https://doi.org/10.5281/zenodo.20359708.
2. Jamil, M. and Mahmudi, A.F.L. (2025) “Transaction Records Dataset from a Digital Payment System”. Zenodo. Available at: https://doi.org/10.5281/zenodo.17092322.
3. Laramee, Robert (2026), “Bank Transactions Dataset”, Mendeley Data, V1, doi: 10.17632/dnxtg6n4rv.1
