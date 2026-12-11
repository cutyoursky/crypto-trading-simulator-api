# Crypto Trading Simulator: backend (Django REST API)

REST API for an investment simulator. Users register, get a starting balance of 100,000 USD, and buy and sell cryptocurrencies (BTC, ETH) at live prices from the Finnhub API.

Frontend (Angular): [crypto-trading-simulator-web](https://github.com/cutyoursky/crypto-trading-simulator-web)

## Screenshots
| Quotes and buying | Wallet |
|---|---|
| ![Quotes and buy panel](docs/screenshots/02-quotes-buy.png) | ![Wallet](docs/screenshots/03-wallet.png) |

<sub>Screenshots from a local run with sample prices.</sub>

## Features
- User registration, login and logout
- Live quotes for BTC/USDT and ETH/USDT, fetched asynchronously (`aiohttp`, `asyncio.gather`)
- Buying (with a 3% fee) and selling
- Wallet with current value of each position, and account balance

## Design
Transaction logic uses three design patterns:
- **Strategy**: price calculation with or without a fee (`SimpleValuation`, `FeeValuation`)
- **Factory**: creating buy and sell transactions (`TransactionFactory`)
- **Proxy**: checking that the user exists and is active before a transaction runs (`TransactionProxy`)

## Tech stack
Python, Django, Django REST Framework, SQLite, aiohttp, django-cors-headers

## API endpoints
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/stocks/` | Current quotes |
| POST | `/api/register/` | Register a user |
| POST | `/api/login/` | Log in |
| POST | `/api/logout/` | Log out |
| POST | `/api/stocks/buy/` | Buy |
| POST | `/api/stocks/sell/` | Sell |
| GET | `/api/wallet/?user_id=` | Wallet |
| GET | `/api/balance/?user_id=` | Balance |

## Run locally
```bash
pip install -r requirements.txt
cp .env.example .env          # add your Finnhub API key
python manage.py migrate
python manage.py runserver
```
Get a free API key at [finnhub.io](https://finnhub.io).
