# lab11
Summary of the Practical In this lab I created solution.py in ~/blockchain-labs/lab11 on Kali Linux. In the Bitcoin-like part, Alice's single 1,000-unit UTXO was spent to give Bob a 700-unit output and Alice a 250-unit change output, with a fee of 50, so 700 + 250 + 50 = 1,000. Trying to spend the same input again was rejected as a double-spend. In the Ethereum-like part, Alice started with 1,000 and nonce 0, sent Bob 700 with a 10-unit fee, and ended with 290 and nonce 1, while Bob had 700. Reusing nonce 0 was rejected as a replay. The program printed PASS.

Viva Questions and Answers

Q1. What is a UTXO? Answer: A UTXO (unspent transaction output) is a piece of value that has not been spent yet. In Bitcoin a wallet's balance is the sum of the UTXOs it owns.

Q2. How does a UTXO spend work? Answer: A transaction consumes whole input UTXOs and creates new outputs: one for the receiver and usually one for change back to the sender. The difference between inputs and outputs is the fee.

Q3. Show the UTXO calculation from the lab. Answer: Input 1,000 = Bob 700 + Alice change 250 + fee 50. The genesis:0 output was removed and tx1:0 (Bob) and tx1:1 (Alice) were created.

Q4. Why was the second spend rejected? Answer: genesis:0 had already been deleted from the UTXO set. An output can be spent only once, so this prevents double-spending.

Q5. What is the account model? Answer: Ethereum stores a balance and a nonce for each account. A transfer subtracts amount plus fee from the sender, adds the amount to the receiver and increases the sender's nonce.

Q6. Show the account calculation from the lab. Answer: Alice 1,000 minus 700 minus fee 10 = 290, and her nonce went from 0 to 1. Bob went from 0 to 700.

Q7. What is the purpose of the account nonce? Answer: The nonce numbers each transaction from an account. A transaction must use the next expected nonce, so an old signed transaction cannot be replayed.

Q8. What was the required extension? Answer: The amounts were changed: UTXO spend of 700 with fee 50 producing change 250, and account transfer of 700 with fee 10 leaving Alice 290 and Bob 700.

Q9. What are advantages of the UTXO model? Answer: Transactions are easy to verify in parallel, privacy can be better because new addresses can be used for change, and double-spend checks are simple.

Q10. What are advantages of the account model? Answer: It is simpler to understand and suits smart contracts, because each account and contract has a persistent state and balance.

Q11. Is the 10-unit fee real Ethereum gas? Answer: No. It is an invented fee. Real Ethereum fees are gas used multiplied by the gas price (base fee plus tip).

Q12. What does the lab leave out? Answer: Digital signatures, Bitcoin scripts, real address formats, the mempool and consensus are not modelled.

Conclusion The practical compared two ways of storing value. The UTXO model spends whole outputs and creates change, and stops double-spends by removing spent outputs. The account model updates balances and uses a nonce to stop replays. Both conserve value and charge fees.

