# Shadow
Hello Base
from web3 import Web3
import json

# Connect to Ethereum node (replace with your provider)
w3 = Web3(Web3.HTTPProvider('https://rpc.ankr.com/eth'))  # or 'http://localhost:8545'

# Your account details (NEVER hardcode private keys in production!)
private_key = '0xYOUR_PRIVATE_KEY_HERE'
account = w3.eth.account.from_key(private_key)

# Contract ABI and address (example)
contract_address = '0xContractAddressHere'
abi = json.loads('''[{"inputs":[],"name":"someFunction","outputs":[],"stateMutability":"nonpayable","type":"function"}]''')

contract = w3.eth.contract(address=contract_address, abi=abi)

# Build the transaction
tx = contract.functions.someFunction().build_transaction({
    'from': account.address,
    'nonce': w3.eth.get_transaction_count(account.address),
    'gas': 200000,
    'gasPrice': w3.eth.gas_price,
    'chainId': 1  # Mainnet; use 5 for Goerli, 11155111 for Sepolia, etc.
})

# Sign the transaction
signed_tx = w3.eth.account.sign_transaction(tx, private_key)

# Send the signed transaction
tx_hash = w3.eth.send_raw_transaction(signed_tx.raw_transaction)

print(f"Transaction sent! Hash: {w3.to_hex(tx_hash)}")

# Wait for receipt (optional)
receipt = w3.eth.wait_for_transaction_receipt(tx_hash)
print(f"Transaction confirmed in block: {receipt.blockNumber}")
