here is the new code v2

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Rays Wallet</title>
<meta name="theme-color" content="#FFD700" />
<style>
  body { font-family: -apple-system, BlinkMacSystemFont, sans-serif; margin: 0; padding: 2em; background: #fffbe6; color: #333; max-width: 500px; margin: 0 auto; }
  h1 { color: #ffaa00; text-align: center; }
  button { padding: 1em; margin: 0.5em 0; font-size: 1em; background: #ffaa00; border: none; color: white; border-radius: 8px; width: 100%; cursor: pointer; font-weight: bold; }
  button:hover { background: #e69900; }
  input { padding: 0.8em; margin: 0.4em 0; width: 100%; box-sizing: border-box; border: 1px solid #ccc; border-radius: 5px; font-size: 1em; }
  #address, #balance { font-weight: bold; word-break: break-all; margin-bottom: 1em; background: #fff; padding: 0.5em; border-radius: 5px; border: 1px solid #eee; }
  .card { background: #fff; padding: 1.5em; border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); margin-top: 1em; }
</style>
</head>
<body>
  <h1>🔆 Rays Wallet</h1>

  <div class="card">
    <p>Connected Wallet:</p>
    <div id="address">Not connected</div>
    <p>RAYS Balance:</p>
    <div id="balance">--</div>

    <button id="connectBtn" onclick="connectWallet()">Connect Wallet</button>
    <button id="refreshBtn" onclick="getBalance()" style="display:none;">Check Balance</button>
  </div>

  <div class="card">
    <p>Send RAYS:</p>
    <input type="text" id="to" placeholder="Recipient address (0x...)" />
    <input type="text" id="amount" placeholder="Amount (e.g. 1.5)" />
    <button onclick="sendRays()">Send</button>
  </div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/ethers/6.13.2/ethers.umd.min.js"></script>
<script>
const raysAddress = "REPLACE_WITH_DEPLOYED_CONTRACT";
const abi = [
  "function balanceOf(address) view returns (uint256)",
  "function transfer(address to, uint256 amount) returns (bool)",
  "function decimals() view returns (uint8)"
];

let provider, signer, contract, userAddress;
let tokenDecimals = 18;

async function connectWallet() {
  if (!window.ethereum) return alert("Web3 provider not detected. Please install MetaMask or use a Web3 browser.");
  
  try {
    provider = new ethers.BrowserProvider(window.ethereum);
    signer = await provider.getSigner();
    userAddress = await signer.getAddress();
    
    document.getElementById("address").textContent = userAddress;
    document.getElementById("connectBtn").textContent = "Wallet Connected";
    document.getElementById("refreshBtn").style.display = "block";

    if (raysAddress !== "REPLACE_WITH_DEPLOYED_CONTRACT" && ethers.isAddress(raysAddress)) {
      contract = new ethers.Contract(raysAddress, abi, signer);
      try {
        tokenDecimals = await contract.decimals();
      } catch (e) {
        tokenDecimals = 18;
      }
      await getBalance();
    } else {
      alert("Please update raysAddress with your deployed contract address in index.html.");
    }
  } catch (err) {
    alert("Connection failed: " + err.message);
  }
}

async function getBalance() {
  if (!contract || !userAddress) return alert("Connect wallet first or set contract address.");
  try {
    const bal = await contract.balanceOf(userAddress);
    document.getElementById("balance").textContent = ethers.formatUnits(bal, tokenDecimals) + " RAYS";
  } catch (err) {
    alert("Failed to fetch balance: " + err.message);
  }
}

async function sendRays() {
  if (!contract || !userAddress) return alert("Connect wallet first.");
  
  const to = document.getElementById("to").value.trim();
  const amountVal = document.getElementById("amount").value.trim();
  
  if (!ethers.isAddress(to)) return alert("Invalid recipient address.");
  if (!amountVal || isNaN(amountVal) || Number(amountVal) <= 0) return alert("Enter a valid positive amount.");
  
  try {
    const parsedAmount = ethers.parseUnits(amountVal, tokenDecimals);
    const tx = await contract.transfer(to, parsedAmount);
    alert("Transaction submitted: " + tx.hash);
    await tx.wait();
    alert("Transfer complete!");
    await getBalance();
  } catch (err) {
    alert("Transaction failed: " + (err.reason || err.message));
  }
}
</script>
</body>
</html>
