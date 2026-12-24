# 💰 dt money

Personal finance app to register income and expenses and follow the balance. I built it during Rocketseat's Ignite ReactJS course to practice React with TypeScript.

![dt money dashboard with income, outcome, total and the list of transactions](docs/screenshot.png)

## Features

- Register income and expenses with title, value and category.
- See income, outcome and total, updated after each new transaction.
- Values and dates shown in the Brazilian format.

## Tech

<img src="https://skillicons.dev/icons?i=react,ts,styledcomponents" alt="React, TypeScript and styled-components" height="40">

- **React 17 and TypeScript**, bootstrapped with Create React App.
- **Context API with a custom hook** (`useTransactions`) to share transactions between components.
- **styled-components** for styling and **react-modal** for the transaction form.
- **Axios** for requests and **MirageJS** to simulate the API in the browser, so there is no backend to run.

## Running

You need Node.js and Yarn 1.

```bash
git clone https://github.com/i-ramoss/dtmoney.git
cd dtmoney
yarn install
yarn start
```

Open <http://localhost:3000>. Keep this port, because the simulated API uses it.

Transactions are kept in memory, so reloading the page restores the sample data.
