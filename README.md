# Moonshot Swap Transaction Backend

This is a Node.js and Express backend project that facilitates moonshot swap transactions using moonshot-sdk, TypeScript, Solana web3, and solana/spl-token. It listens for swap (buy/sell) requests and creates transactions accordingly. The project is deployable to Vercel.

[![Twitter](https://img.shields.io/badge/Twitter-@toptrendev-black?style=for-the-badge&logo=twitter&logoColor=1DA1F2)](https://x.com/toptrendev)
[![Discord](https://img.shields.io/badge/Discord-toptrendev-black?style=for-the-badge&logo=discord&logoColor=5865F2)](https://discord.com/users/648385188774019072)
[![Telegram](https://img.shields.io/badge/Telegram-@toptrendev_641-black?style=for-the-badge&logo=telegram&logoColor=2CA5E0)](https://t.me/toptrendev_641)

## Features
- Handle swap (buy/sell) requests.
- Create moonshot swap transactions.
- Integration with Solana blockchain.
- Deployable to Vercel.

## Technologies
- Node.js
- Express.js
- TypeScript
- moonshot-sdk
- @solana/web3.js
- @solana/spl-token

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/TopTrenDev/solana-moonshot-swap.git
   cd moonshot-swap
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Update the `config.ts` file with any additional configuration settings as needed.

## Usage
### Starting the Project
To start the project, run:
```bash
npm start
```
or
```bash
yarn start
```

The project will run at:
```
http://localhost:9000
```

### Swap Endpoint
The swap endpoint is available at:
```
http://localhost:9000/api/moonshot/swap
```

### Creating Transactions
To create a transaction, use the following parameters:

- `mintAddress`: Token mint address for buying/selling.
- `amount`: When buying, input SOL amount; when selling, omit this value.
- `tradeDirection`: Use `"BUY"` for buying and `"SELL"` for selling.
- `slippageBps`: Default is `100` and can be omitted.
