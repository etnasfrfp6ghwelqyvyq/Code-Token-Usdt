import os
import json
from decimal import Decimal
from web3 import Web3
from dotenv import load_dotenv

load_dotenv()

# ==========================================
# 1. เชื่อมต่อ Ethereum Mainnet
# ==========================================
RPC_LIST = [
    "https://publicnode.com",
    "https://llamarpc.com",
    "https://ankr.com",
    "https://cloudflare-eth.com"
]

w3 = None
for url in RPC_LIST:
    try:
        provider = Web3(Web3.HTTPProvider(url, request_kwargs={'timeout': 10}))
        if provider.is_connected():
            w3 = provider
            print(f"[เชื่อมต่อสำเร็จ] ใช้งาน RPC: {url}")
            break
    except Exception:
        continue

if not w3:
    raise ConnectionError("ไม่สามารถเชื่อมต่อกับ Ethereum Mainnet ได้ กรุณาตรวจสอบอินเทอร์เน็ต")

# ==========================================
# 2. ข้อมูลกระเป๋าผู้ส่ง (ดึงจากไฟล์ .env)
# ==========================================
SENDER_ADDRESS = os.getenv("SENDER_ADDRESS")
PRIVATE_KEY = os.getenv("PRIVATE_KEY")

if not SENDER_ADDRESS or not PRIVATE_KEY:
    raise ValueError("กรุณากรอก SENDER_ADDRESS และ PRIVATE_KEY ในไฟล์ .env ให้เรียบร้อยก่อนรัน")

SENDER_CHECKSUM = w3.to_checksum_address(SENDER_ADDRESS)

# ==========================================
# 3. ข้อมูลธุรกรรมและ Smart Contract (ยอดอัปเดตล่าสุด)
# ==========================================
CHAIN_ID = 1
USDT_CONTRACT_ADDRESS = w3.to_checksum_address("0xdAC17F958D2ee523a2206206994597C13D831ec7")
RECIPIENT_ADDRESS = w3.to_checksum_address("0x4B156e0D4dA496F866DC15cF125B0F98eda4644e")

# ยอดเงินอัปเดต: 1,667,244.867954 USDT (ทศนิยม 6 ตำแหน่ง)
AMOUNT_USDT_STR = "1667244.867954"
DECIMALS = 6
AMOUNT_BASE_UNITS = int(Decimal(AMOUNT_USDT_STR) * (10 ** DECIMALS))  # 1667244867954

ERC20_ABI = [
    {
        "constant": False,
        "inputs": [{"name": "_to", "type": "address"}, {"name": "_value", "type": "uint256"}],
        "name": "transfer",
        "outputs": [{"name": "", "type": "bool"}],
        "type": "function"
    },
    {
        "constant": True,
        "inputs": [{"name": "_owner", "type": "address"}],
        "name": "balanceOf",
        "outputs": [{"name": "balance", "type": "uint256"}],
        "type": "function"
    }
]

usdt_contract = w3.eth.contract(address=USDT_CONTRACT_ADDRESS, abi=ERC20_ABI)

# ==========================================
# 4. ตรวจสอบยอดคงเหลือ (ETH และ USDT)
# ==========================================
eth_balance_wei = w3.eth.get_balance(SENDER_CHECKSUM)
eth_balance = w3.from_wei(eth_balance_wei, 'ether')
usdt_balance_raw = usdt_contract.functions.balanceOf(SENDER_CHECKSUM).call()
usdt_balance = Decimal(usdt_balance_raw) / Decimal(10 ** DECIMALS)

print("\n--- ยอดเงินในกระเป๋าผู้ส่ง ---")
print(f"Address : {SENDER_CHECKSUM}")
print(f"ETH     : {eth_balance:.6f} ETH")
print(f"USDT    : {usdt_balance:,.6f} USDT")

if usdt_balance_raw < AMOUNT_BASE_UNITS:
    raise ValueError(f"ยอด USDT ไม่เพียงพอ (ต้องการ {AMOUNT_USDT_STR} USDT แต่มี {usdt_balance:,.6f} USDT)")

# ==========================================
# 5. คำนวณ Gas และสร้างโครงสร้างธุรกรรม (EIP-1559)
# ==========================================
nonce = w3.eth.get_transaction_count(SENDER_CHECKSUM)
latest_block = w3.eth.get_block("latest")
base_fee = latest_block["baseFeePerGas"]
max_priority_fee = w3.eth.max_priority_fee
max_fee_per_gas = (base_fee * 2) + max_priority_fee

estimated_gas = usdt_contract.functions.transfer(
    RECIPIENT_ADDRESS, AMOUNT_BASE_UNITS
).estimate_gas({"from": SENDER_CHECKSUM})

gas_limit = int(estimated_gas * 1.2)
estimated_gas_cost_eth = w3.from_wei(gas_limit * max_fee_per_gas, 'ether')

if eth_balance < estimated_gas_cost_eth:
    raise ValueError(f"ยอด ETH ไม่พอจ่ายค่า Gas (ต้องการประมาณ {estimated_gas_cost_eth:.6f} ETH)")

tx_params = {
    "chainId": CHAIN_ID,
    "from": SENDER_CHECKSUM,
    "nonce": nonce,
    "gas": gas_limit,
    "maxFeePerGas": max_fee_per_gas,
    "maxPriorityFeePerGas": max_priority_fee,
}

transaction = usdt_contract.functions.transfer(
    RECIPIENT_ADDRESS, AMOUNT_BASE_UNITS
).build_transaction(tx_params)

print("\n--- รายละเอียดธุรกรรม ---")
print(f"To (Recipient) : {RECIPIENT_ADDRESS}")
print(f"Amount         : {AMOUNT_USDT_STR} USDT ({AMOUNT_BASE_UNITS} units)")
print(f"Nonce          : {nonce}")
print(f"Gas Limit      : {gas_limit}")
print(f"Max Gas Cost   : ~{estimated_gas_cost_eth:.6f} ETH")

# ==========================================
# 6. ลงนาม (Sign) และส่งธุรกรรมจริงทันที
# ==========================================
EXECUTE_SEND = True

if EXECUTE_SEND:
    print("\nกำลังลงนามและส่งธุรกรรมขึ้นเครือข่าย...")
    signed_tx = w3.eth.account.sign_transaction(transaction, private_key=PRIVATE_KEY)
    tx_hash = w3.eth.send_raw_transaction(signed_tx.raw_transaction)
    tx_hash_hex = w3.to_hex(tx_hash)
    
    print(f"ส่งสำเร็จ! Transaction Hash: {tx_hash_hex}")
    print(f"ติดตามสถานะ: https://etherscan.io{tx_hash_hex}")
    
    print("กำลังรอการยืนยันบนบล็อกเชน...")
    receipt = w3.eth.wait_for_transaction_receipt(tx_hash)
    status_text = "SUCCESS" if receipt.status == 1 else "FAILED"
    print(f"ผลลัพธ์ธุรกรรม: {status_text} (Block: {receipt.blockNumber})")
    
    log_data = {
        "status": status_text,
        "txHash": tx_hash_hex,
        "from": SENDER_CHECKSUM,
        "to": RECIPIENT_ADDRESS,
        "amount_usdt": AMOUNT_USDT_STR,
        "amount_base_units": str(AMOUNT_BASE_UNITS),
        "usd_reference": "1666301.21",
        "blockNumber": receipt.blockNumber,
        "gasUsed": receipt.gasUsed
    }
    with open("tx_receipt.json", "w", encoding="utf-8") as f:
        json.dump(log_data, f, indent=4)
    print("บันทึกใบเสร็จธุรกรรมไว้ที่ไฟล์ tx_receipt.json เรียบร้อยแล้ว")
