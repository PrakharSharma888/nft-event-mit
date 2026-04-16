# MIT Alandi Workshop NFT Minting Page

This project is a live dApp webpage for workshop giveaways:

- Student form fields: `name`, `mobile`, `branch`
- Real-time on-chain supply view (`remaining` and `minted`)
- Hard giveaway cap of `50` NFTs
- Wallet-based minting on MST network

## 1) Frontend setup

```bash
npm install
cp .env.example .env
npm run dev
```

Update `.env` with your MST testnet/mainnet details:

- `VITE_RPC_URL`
- `VITE_CHAIN_ID`
- `VITE_CONTRACT_ADDRESS`
- `VITE_BLOCK_EXPLORER`

Current MST testnet defaults already configured:

- Chain ID: `91562037`
- RPC: `https://testnetrpc.mstblockchain.com`
- Explorer: `https://testnet.mstscan.com/`

## 2) Smart contract

Contract source is in `contracts/WorkshopCertificateNFT.sol`.

The frontend currently expects this function signature:

```solidity
function mintWorkshopCertificate(
    address recipient,
    string calldata studentName,
    string calldata mobileNumber,
    string calldata branch
) external returns (uint256);
```

And this read function:

```solidity
function totalSupply() public view returns (uint256);
```

If your existing deployed contract has a different mint function, update `src/config.js` ABI and call logic accordingly.

## 3) Live countdown logic

- On page load: reads `totalSupply()`
- Every 8 seconds: refreshes supply
- On every `Transfer` event: refreshes instantly

Remaining count = `50 - totalSupply`.

## 4) Important production note

`mintWorkshopCertificate` is `onlyOwner` in provided contract for controlled issuing.
So connect owner wallet in the minting panel when issuing certificates.
