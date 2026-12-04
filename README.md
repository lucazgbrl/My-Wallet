# My Wallet

A web application for managing personal expenses.

It lets users record and track their spending through a modern interface connected to a back-end API.

🔗 **Back end:** [my-wallet-api](https://github.com/lucazgbrl/my-wallet-api)
🌐 **Live demo:** [(https://my-wallet-woad.vercel.app/)]

![My Wallet dashboard](./docs/dashboard.png)

## Tech Stack

- Next.js
- React
- Redux
- TypeScript
- Tailwind CSS
- SASS
- Axios

## Features

- User authentication
- Expense dashboard
- Create transactions
- Edit expenses
- Delete expenses
- Responsive interface

## Project Structure

```
src/
├── components
├── pages
├── services
├── contexts
├── hooks
└── styles
```

## Getting Started

### Prerequisites

The [My Wallet API](https://github.com/lucazgbrl/my-wallet-api) must be running.

### Installation

```bash
# Clone the repository
git clone https://github.com/lucazgbrl/my-wallet.git

# Enter the project folder
cd my-wallet

# Install dependencies
npm install

# Run the development server
npm run dev
```

The app will be available at `http://localhost:3000`.

### API integration

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_API_URL=http://localhost:3333
```

## Author

**Lucas Gabriel**
[github.com/lucazgbrl](https://github.com/lucazgbrl)
