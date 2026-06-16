# base432ccimport time
from collections import defaultdict, Counter
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 50
SPECIALIZATION_THRESHOLD = 0.80
MIN_INTERACTIONS = 10

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Detecting specialized wallets...\n")

    last_block = w3.eth.block_number

    wallet_tokens = defaultdict(Counter)

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = w3.eth.get_logs({
                    "fromBlock": current_block - WINDOW_BLOCKS,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]
                })


                for log in logs:

                    token = log["address"]

                    sender = decode_address(
                        log["topics"][1]
                    )

                    receiver = decode_address(
                        log["topics"][2]
                    )


                    if sender != ZERO:
                        wallet_tokens[sender][token] += 1


                    if receiver != ZERO:
                        wallet_tokens[receiver][token] += 1


                print(
                    f"\nBlocks "
                    f"{current_block - WINDOW_BLOCKS}"
                    f" -> {current_block}"
                )


                for wallet, tokens in wallet_tokens.items():

                    total = sum(tokens.values())

                    if total < MIN_INTERACTIONS:
                        continue


                    top_token, top_count = (
                        tokens.most_common(1)[0]
                    )

                    concentration = (
                        top_count / total
                    )


                    if concentration >= SPECIALIZATION_THRESHOLD:

                        print("🎯 Specialized Wallet")
                        print("Wallet:", wallet)
                        print(
                            "Main token:",
                            top_token
                        )
                        print(
                            "Concentration:",
                            round(
                                concentration * 100,
                                2
                            ),
                            "%"
                        )
                        print(
                            "Interactions:",
                            total
                        )
                        print()


                last_block = current_block


            time.sleep(3)


        except Exception as e:

            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
