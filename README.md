# Multi-Currency Crypto Wallet

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![Ethers.js](https://img.shields.io/badge/Ethers.js-5.2-2535A0?style=for-the-badge&logo=ethereum&logoColor=white) ![Bitcoin](https://img.shields.io/badge/Bitcoinjs--lib-5.1-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)

## Автор

**Розробник:** Сергій Щербаков
**Email:** sergiyscherbakov@ukr.net
**Telegram:** @s_help_2010

### 💰 Підтримати розробку
Задонатити на каву USDT (BINANCE SMART CHAIN):
**`0xDFD0A23d2FEd7c1ab8A0F9A4a1F8386832B6f95A`**

---

A comprehensive web-based cryptocurrency wallet application that supports multiple blockchain networks including Ethereum, ERC20 tokens, and Bitcoin.

## Features

- **Multi-Currency Support**: Manage Ethereum (ETH), ERC20 tokens, and Bitcoin (BTC) from a single interface
- **MetaMask Integration**: Seamless connection with MetaMask for Ethereum transactions
- **Bitcoin Testnet Support**: Full Bitcoin testnet wallet functionality with PSBT transactions
- **Real-time Balance Display**: Automatic balance updates for all supported currencies
- **Transaction Management**: Send and receive cryptocurrency with user-friendly forms
- **Responsive UI**: Clean and intuitive interface with wallet switching functionality
- **Secure Key Management**: Client-side cryptographic operations

## Technologies

- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **Blockchain Libraries**:
  - `ethers.js` v5.2 - Ethereum blockchain interaction
  - `bitcoinjs-lib` v5.1.7 - Bitcoin transaction creation and signing
- **APIs**:
  - MetaMask Web3 Provider
  - BlockCypher API for Bitcoin operations
- **Smart Contracts**: ERC20 token standard (SERToken)

## Project Structure

```
├── Index.html              # Main HTML file with wallet UI
├── Text.html               # Additional documentation/text page
├── styles.css              # Application styling
├── index.js                # Legacy combined wallet logic
├── eth.js                  # Ethereum wallet functionality
├── erc20.js                # ERC20 token wallet functionality
├── BTC.js                  # Bitcoin wallet functionality
├── SERToken.json           # ERC20 token ABI and contract details
├── SendERC20.txt           # ERC20 transaction instructions
├── images/                 # Image assets
│   ├── img001.jpg         # Background image
│   └── 1.jpg              # Additional image
└── .gitignore             # Git ignore rules
```

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd <repository-name>
   ```

2. **Prerequisites**:
   - Modern web browser (Chrome, Firefox, Brave, Edge)
   - MetaMask extension installed
   - HTTP server (for local testing)

3. **Run locally**:
   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Node.js
   npx http-server
   ```

4. **Access the application**:
   ```
   http://localhost:8000/Index.html
   ```

## Usage

### Connecting to Ethereum

1. Click "Connect Metamask" button
2. Approve connection in MetaMask popup
3. Select network (Ethereum, ERC20, or BTC) from top navigation
4. View balance and account address

### Sending Ethereum (ETH)

1. Connect to MetaMask
2. Select "ETH" tab
3. Enter recipient address and amount
4. Click "Send" button
5. Confirm transaction in MetaMask

### Working with ERC20 Tokens

1. Connect to MetaMask
2. Select "ERC20" tab
3. Token details automatically loaded (SERToken)
4. Enter recipient address and token amount
5. Click "Send" button
6. Confirm transaction in MetaMask

### Bitcoin Testnet Transactions

1. Click "Connect BTC" button
2. View Bitcoin testnet balance
3. Enter recipient address, amount, and fee
4. Click "Send" button
5. Transaction broadcast to testnet

## Code Architecture

### eth.js - Ethereum Module

**Key Functions**:

- `onConnect()`: Connects to MetaMask and initializes Web3Provider
- `prepareEthWrapper()`: Updates UI with balance and account info
- `onSendEth()`: Handles ETH transfer transactions
- `validate()`: Validates Ethereum addresses and amounts
- `toDecimals() / fromDecimals()`: Converts between decimal and wei units

**Global State**:
```javascript
window.ethData = {
    provider: Web3Provider,
    signer: Signer,
    userAddress: string,
    chainId: number
}
```

### erc20.js - ERC20 Token Module

**Key Functions**:

- `prepareERC20Wrapper()`: Loads token contract and displays balance
- `onSendERC20()`: Executes ERC20 token transfers
- `getCurrentBalance()`: Fetches token balance for connected address
- `validate()`: Validates addresses and token amounts

**Token Configuration**:
```javascript
ERC20Address = "0xab98f7439a8e57cec30cb36e5152316ce7ba3372"
ABI loaded from: SERToken.json
```

### BTC.js - Bitcoin Module

**Key Functions**:

- `connectBTC()`: Initializes Bitcoin testnet connection
- `onSendBTC()`: Creates and broadcasts Bitcoin transactions
- `changeSwitcherState()`: Manages wallet tab switching

**Bitcoin Configuration**:
```javascript
network: bitcoinjs.networks.testnet
address type: P2WPKH (Native SegWit)
API: BlockCypher testnet API
```

**Transaction Flow**:
1. Fetch UTXOs from BlockCypher API
2. Create PSBT (Partially Signed Bitcoin Transaction)
3. Sign transaction with private key
4. Broadcast to network via BlockCypher

### SERToken Smart Contract

**Contract Details**:
- **Name**: SER Token
- **Symbol**: SER
- **Decimals**: 12
- **Type**: ERC20 with Ownable and Burnable extensions
- **Features**:
  - Minting (owner only)
  - Burning
  - Transfer functionality
  - Allowance mechanism

**Key Methods**:
```solidity
- balanceOf(address): Returns token balance
- transfer(address, uint256): Transfer tokens
- approve(address, uint256): Approve spending
- mint(address, uint256): Mint new tokens (owner only)
- burn(uint256): Burn tokens
```

## Security Considerations

**Important Notes**:

1. **Private Key Exposure**: The Bitcoin private key is hardcoded in `BTC.js:2`. This is for educational/testnet purposes only.
   - Never commit private keys to repositories
   - Use environment variables or secure key management systems in production

2. **Testnet Only**: Bitcoin functionality uses testnet. For mainnet:
   - Change `bitcoinjs.networks.testnet` to `bitcoinjs.networks.bitcoin`
   - Update BlockCypher API endpoints from `/btc/test3/` to `/btc/main/`

3. **Client-Side Security**:
   - All cryptographic operations happen client-side
   - Private keys never leave the browser
   - MetaMask provides secure key management for Ethereum

4. **API Rate Limits**: BlockCypher API has rate limits. Consider implementing:
   - Request throttling
   - Error handling for rate limit responses
   - Alternative API providers

## Development Guide

### Adding a New Token

1. Deploy ERC20 contract or get existing contract address
2. Update `ERC20Address` in `erc20.js`
3. Replace `SERToken.json` with new token ABI
4. Test on testnet first

### Modifying UI

- Edit `Index.html` for structure
- Update `styles.css` for styling
- Background image: `images/img001.jpg`

### Extending Functionality

**Adding new blockchain**:
1. Create new module file (e.g., `polygon.js`)
2. Add UI section in `Index.html`
3. Implement connect and send functions
4. Update `changeSwitcherState()` in `BTC.js`

## API Documentation

### BlockCypher API Endpoints

**Get Address Balance**:
```
GET https://api.blockcypher.com/v1/btc/test3/addrs/{address}/balance
```

**Get Address Details**:
```
GET https://api.blockcypher.com/v1/btc/test3/addrs/{address}
```

**Broadcast Transaction**:
```
POST https://api.blockcypher.com/v1/btc/test3/txs/push
Body: { "tx": "<hex-encoded-transaction>" }
```

### Ethers.js Key Methods

**Connect Provider**:
```javascript
const provider = new ethers.providers.Web3Provider(window.ethereum);
await provider.send('eth_requestAccounts', []);
```

**Send Transaction**:
```javascript
const tx = await signer.sendTransaction({
    to: recipientAddress,
    value: ethers.utils.parseEther(amount)
});
await tx.wait();
```

**Interact with Contract**:
```javascript
const contract = new ethers.Contract(address, abi, signer);
const tx = await contract.transfer(to, amount);
await tx.wait();
```

## Testing

### Ethereum Testnet

1. Get test ETH from faucets:
   - Sepolia: https://sepoliafaucet.com/
   - Goerli: https://goerlifaucet.com/

2. Add testnet to MetaMask
3. Test transactions with small amounts

### Bitcoin Testnet

1. Get testnet BTC:
   - https://testnet-faucet.com/btc-testnet/
   - https://coinfaucet.eu/en/btc-testnet/

2. Address in code: `tb1q00dkr92dyljwp4e547ukg25449a3598e4h407s`

## Troubleshooting

### MetaMask Connection Issues

- Ensure MetaMask is unlocked
- Check browser console for errors
- Verify network selection in MetaMask
- Try refreshing the page

### Bitcoin Transaction Failures

- Verify sufficient balance for amount + fee
- Check if UTXO is available (requires previous transaction)
- Ensure BlockCypher API is accessible
- Verify address format (P2WPKH - starts with `tb1` for testnet)

### ERC20 Token Not Showing

- Verify token contract address
- Check if ABI is correctly loaded
- Ensure connected to correct network
- Import token manually in MetaMask

## Roadmap

- [ ] Add support for multiple ERC20 tokens
- [ ] Implement transaction history
- [ ] Add QR code generation for addresses
- [ ] Support for hardware wallets
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] NFT gallery integration
- [ ] Gas fee estimation and optimization

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## License

This project is provided for educational purposes. Use at your own risk.

---

**Disclaimer**: This wallet is for educational and testnet purposes only. Never use with real mainnet cryptocurrency without proper security audits and key management solutions.
