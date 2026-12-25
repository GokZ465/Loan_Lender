# LoanLender — Peer-to-Peer Lending Application Prototype

**React · Node.js · Express · Firebase · Stripe**

[Demo deployment](https://loanlender.netlify.app/) · [Source code](https://github.com/GokZ465/Loan_Lender)

LoanLender is a web application prototype exploring the borrower and lender experience: users can request loans based on specified criteria and browse opportunities to lend.

## Features explored

- User-facing borrower and lender flows
- Loan request and eligibility-related inputs
- Frontend and backend separation
- Firebase integration and Stripe-related application code

## Stack

| Layer | Technology |
| --- | --- |
| Client | React |
| Server | Node.js, Express |
| Services | Firebase, Stripe |

## Local setup

```bash
git clone https://github.com/GokZ465/Loan_Lender.git
cd Loan_Lender
npm install
cd server && npm install && npm run devStart
```

In a separate terminal:

```bash
cd Loan_Lender/client
npm install
npm start
```

**Note:** Setup may require valid development configuration for third-party services. Use test-mode credentials for any payment-provider integration.

## Security / product disclaimer

This is a **learning/prototype project**, not a regulated lending service and not financial advice. The presence of a payment integration does not imply production-ready financial compliance, secure payment handling, or a verified credit-risk model. Do not use real financial data or real-money transactions with an unreviewed instance.

## Contributors

[Gokul Eswaran](https://github.com/GokZ465) · [Kiran Vishwak](https://github.com/Vishwak-Kiran)
