# Zephyrlink Fibre Customer Analytics

## Project overview

Zephyrlink Fibre is a home broadband company in India. It launched in Mumbai, Bengaluru and Pune in January 2023 and now sells six fibre internet plans in more than 40 cities.

This project uses the company's customer records to understand who its customers are, which of them leave, and what that costs the business.

The data is a random sample of customer accounts, exported on 30 November 2026. Each row is one account and covers:

- **Who the customer is:** city, state, gender and age group
- **What they buy:** plan, contract length and streaming add-on
- **What they pay:** monthly charge, total billed and payment method
- **How they use the service:** average monthly data and recent support tickets
- **Whether they stayed:** sign-up date, months as a customer and, if they left, the date

The export combines sales and billing records that write dates, money and names differently, so the first step was cleaning it. After removing duplicates and fixing errors, 4,000 customers remain. The work is in [`data-cleaning`](data-cleaning/zephyrlink_cleaning_notebook.ipynb).

Zephyrlink Fibre is a fictional company and the data is made up for practice.

## Why this project

Broadband is a subscription business: a customer is worth more the longer they stay. When one cancels, the company loses that income every month from then on, and has to win a new customer just to get back to where it was.

In this sample, 863 of the 4,000 customers (21.6%) have already left. Together they had been paying about ₹9.2 lakh (₹922,000) a month. The customers who remain pay about ₹30.5 lakh (₹3.05 million) a month.

Two early patterns suggest the losses are concentrated in certain groups:

- **Contract type:** 30.4% of month-to-month customers have left, compared with 13.4% on one-year and 7.0% on two-year contracts.
- **Timing:** 74% of the customers who left did so within their first 12 months.

These patterns show where to look, not what causes customers to leave.

The business problem is that Zephyrlink is losing customers and needs to know where to act first. This project sets out to answer three questions:

1. How many customers leave?
2. What does it cost the company?
3. Which customers are most likely to leave?

The answers can help Zephyrlink focus its effort on the customers it is most at risk of losing.
