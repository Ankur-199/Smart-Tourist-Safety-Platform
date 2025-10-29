# 🏛️ Digital Tourist ID Platform

A comprehensive blockchain-based digital tourist identification system with advanced features including hash-based IDs, OTP authentication, admin controls, and responsive theming.

## 🌟 Features

### 🔐 **Security & Authentication**
- **Hash-based Tourist IDs**: Unique cryptographic identifiers (0x...)
- **KYC Verification**: Document verification through dummy KYC database
- **OTP System**: One-time passwords sent via email for secure login
- **Admin-only Registration**: Controlled access for tourist registration
- **Blockchain Verification**: Immutable verification records

### 📱 **QR Code & Scanning**
- **QR Code Generation**: Dynamic QR codes for each tourist ID
- **Camera Scanning**: Real-time QR code scanning for verification
- **Mobile-First Design**: Optimized for mobile devices
- **Offline Capability**: QR codes work without internet connection

### 🎨 **User Experience**
- **Light/Dark Themes**: User-preferable theme switching
- **Responsive Design**: Works on all device sizes
- **Modern UI/UX**: Clean, intuitive interface with enhanced visuals
- **Real-time Updates**: Live data synchronization
- **Email Notifications**: OTP and verification emails

### 🏗️ **Architecture**
- **On-chain Data**: Minimal, public, immutable (tourist ID, dates, status)
- **Off-chain Data**: Private, detailed records (KYC, contacts, etc.)
- **KYC Service**: Separate verification service with dummy database
- **Smart Contracts**: Automated verification and management
- **RESTful APIs**: Clean backend integration
- **Email Service**: Automated email notifications

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn
- Git

### Installation

# Smart Tourist — Digital Tourist identity platform

This repository contains a multi-component prototype for a digital tourist identity system that combines:
- a Node.js frontend and admin UI (`frontend/`)
- a Node.js backend API (`Backend/`)
- smart contracts and deployment scripts using Hardhat (`Blockchain/`)
- a small KYC verifier service (`KYC-Verifier/`)
- some ML / AI helper scripts and models at the repo root

This README describes how the parts are organized and how to run the main services locally on Windows (PowerShell).

## Quick overview

- Frontend: `frontend/` — Express-based server, public assets, multilingual UI, and client JS.
- Backend: `Backend/` — Express API, database integration, email/OTP helpers, controller code.
- Blockchain: `Blockchain/` — Hardhat project, contract source, and deployment scripts.
- KYC-Verifier: `KYC-Verifier/` — small mock KYC service used by admin registration flows.
- ML/AI: Python scripts and models (e.g., `ai_service.py`, `requirements.txt`, `lstm_autoencoder (1).keras`).

## Prerequisites

- Node.js (>=16 recommended)
- npm (or yarn)
- Python 3.8+ (only if you plan to run the ML/AI components)
- Git

On Windows use PowerShell (these examples assume PowerShell as your shell).

## Recommended quick-start (local development)

1. Open a PowerShell window and clone the repo (if you haven't):

```powershell
git clone <your-repo-url>
cd "c:\Users\ankur\Downloads\smart-tourist-final-main\smart-tourist-final-main"
```

2. Install dependencies for each component (example commands):

```powershell
# Blockchain
cd .\Blockchain
npm install

# Backend
cd ..\Backend
npm install

# Frontend
cd ..\frontend
npm install

# (Optional) KYC verifier
cd ..\KYC-Verifier
npm install

# Return to project root
cd ..
```

3. Prepare environment variables

- There are `.env` files in some folders (for example `frontend/.env` and `Backend/.env`). Create or edit them with the values required by each service. Typical variables:
	- PORT (where the service listens)
	- DATABASE_URL or DB config (if applicable)
	- EMAIL_USER / EMAIL_PASS (for SMTP used by Backend)
	- Any API keys used by ML or third-party integrations

4. Start a local Hardhat node and deploy contracts (Blockchain)

```powershell
cd .\Blockchain
npx hardhat node
# in a new PowerShell terminal (keep the node running):
cd .\Blockchain
npx hardhat run .\scripts\deployV2.js --network localhost
```

5. Start Backend and Frontend

Start the backend (new terminal):

```powershell
cd .\Backend
node server.js
# or if package.json defines a start script: npm start
```

Start the frontend (new terminal):

```powershell
cd .\frontend
node server.js
# or npm start depending on package.json
```

6. (Optional) Start the KYC verifier

```powershell
cd .\KYC-Verifier
node server.js
```

7. (Optional) ML / AI helpers

Install Python deps and run tests or scripts:

```powershell
cd .
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python ai_service.py   # or other helper scripts
```

## Useful repository scripts and test files

- Root batch starters (Windows): `start-complete-system.bat`, `start-backend.bat`, `start-services-quick.bat`, `stop-all-services.bat` — these are convenience scripts. Inspect them before running.
- Backend tests & checks: `Backend/test-*.js` — small integration tests and examples.
- Frontend demo pages: `frontend/public/` and server in `frontend/server.js`.
- Blockchain contract: `Blockchain/contracts/TouristIDV2.sol` and deploy script `Blockchain/scripts/deployV2.js`.

## Environment & configuration notes

- Always check `package.json` in each component directory for exact start/test scripts.
- If the backend or frontend requires a `.env`, copy the example or create one with required keys before starting.

## Common troubleshooting

- If ports are in use, change `PORT` in the corresponding `.env` file or pass the port as an environment variable.
- If Hardhat deploy fails, ensure `npx hardhat node` is running and you're deploying against `localhost`.
- Email sending: ensure `EMAIL_USER` and `EMAIL_PASS` are valid and SMTP less-secure-app access is configured if using Gmail (or use an app-password).

## Tests

- There are multiple small test files in the repo (search for `test-*.js`) for quick checks. Run them with node or check package.json for test scripts per folder.

## Contributing

- Fork, branch, make changes, and create a PR. Add tests for new behaviour where applicable.

## Next steps & recommendations

- Add a `README.md` in subfolders (`Backend/`, `frontend/`, `Blockchain/`) with component-specific instructions and `npm start` script examples.
- Add short `npm` scripts to standardize starting each service (e.g., `npm run start:dev`) if not present.
- If you want, I can:
	- add per-component READMEs, or
	- create a single `start-all` script (cross-platform) that launches the services in the correct order.

---

If you'd like, I can now also create short READMEs inside `Backend/` and `frontend/` that show the exact `npm` commands based on their `package.json` files—tell me which you'd like next.
