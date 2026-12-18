# ERES: Decentralized Health Records with AI Diagnosis

ERES is a health-records dApp with three portals (Admin, Doctor and Patient). Records, appointments and prescriptions are stored in a Solidity smart contract, documents go to IPFS, and the app includes a skin-disease detection screen backed by a Python model I trained.

Final-year B.Tech project (Dec 2024 - May 2025).

## Screenshots

Taken from a local run on a Hardhat test chain with sample data.

| Patient dashboard | Doctor profile |
|---|---|
| ![Patient dashboard](screenshots/02-patient-dashboard.jpg) | ![Doctor profile](screenshots/05-doctor-profile.jpg) |
| **Appointments** | **Medicine shop** |
| ![Appointments](screenshots/03-appointments.jpg) | ![Medicine shop](screenshots/04-medicine-shop.jpg) |
| **Wallet welcome screen** | **Skin disease detection** |
| ![Welcome screen](screenshots/01-welcome.jpg) | ![Skin detection](screenshots/06-skin-detection.jpg) |

## What it does

**Admin**
- Approves doctor registrations and sets registration and appointment fees
- Manages the medicine catalogue (price, stock, discount, active status)

**Doctor**
- Registers with a profile (stored on IPFS) and waits for admin approval
- Sees booked appointments, completes them and prescribes medicine
- Updates a patient's medical history

**Patient**
- Registers, books appointments with approved doctors and views prescriptions
- Buys prescribed medicine from the in-app shop and keeps an order history

**Shared**
- Wallet login (Web3Modal + ethers.js); the contract enforces role permissions with `onlyAdmin` / `onlyDoctor` modifiers
- On-chain notifications and one-to-one chat between users
- AI assistant chat (OpenAI API)
- **Skin disease detection:** upload a skin image and get the predicted condition, a confidence score, causes and suggested next steps

## AI model

I trained the skin-cancer detection model in Python on 10,108 labelled skin-lesion images. It reached 93% accuracy. The model runs as a separate Python service with a `/predict` endpoint, and the frontend (`Components/Global/SymptomChecker/SkinDetection.jsx`) sends the uploaded image to that endpoint. The training code is not in this repo yet.

## Tech stack

| Layer | Tools |
|---|---|
| Smart contract | Solidity 0.8.17, Hardhat (local node + Holesky testnet) |
| Frontend | Next.js 13, React 18, React Context, ethers.js v5, Web3Modal |
| Storage | IPFS via Pinata |
| AI | Python model service (skin detection), OpenAI API (chat) |

## Project structure

```
contracts/Medical.sol      smart contract: doctors, patients, appointments, prescriptions, medicine, chat
scripts/deploy.js          Hardhat deploy script
Context/                   contract ABI, constants and the React context that talks to the chain
Components/Global/         Admin, Doctor, Patient, Shop, Chat, AI and SkinDetection screens
pages/                     Next.js pages
```

## Run it locally

Requirements: Node.js 18, a browser wallet such as MetaMask, Pinata API keys and an OpenAI API key.

```bash
npm install
npx hardhat node                  # terminal 1: local chain
npm run deploy-local              # terminal 2: deploy the contract
npm run dev                       # start the app on http://localhost:3000
```

Create a `.env` (never commit it) with:

```
NEXT_PUBLIC_HEALTH_CARE=...             # contract address printed by the deploy script
NEXT_PUBLIC_ADMIN_ADDRESS=...           # wallet address of the admin
NEXT_PUBLIC_NETWORK=...
NEXT_PUBLIC_CURRENCY=...
NEXT_PUBLIC_DOCTOR_REGISTER_FEE=...
NEXT_PUBLIC_PATIENT_REGISTER_FEE=...
NEXT_PUBLIC_PATIENT_APPOINMENT_FEE=...
NEXT_PUBLIC_PINATA_AIP_KEY=...
NEXT_PUBLIC_PINATA_SECRECT_KEY=...
NEXT_PUBLIC_OPEN_AI_KEY=...
HOLESKY_URL=...                         # only for testnet deploys
PRIVATE_KEY=...                         # only for testnet deploys
```

To use skin detection, start the Python model service and set `BASE_URL` in `SkinDetection.jsx` to its address.

## Author

Rohan Kumbhar · [LinkedIn](https://linkedin.com/in/rohan-kumbhar-dev) · [GitHub](https://github.com/Rohan334-pro)
