# Soft7 status — 14 Dec 2026

Read at Robinhood Chain block **137,977,294** (2026-12-14 16:07 UTC), chain ID **4663**.

The live collection is `0x73D7b2611509C14078e16f572bE5aC7D91879DC2` (Reynard Soft7, SOFT7). Verified source is `SoftReynard7RH`, solc 0.8.24, verified 8 Oct 2026. The 777-card contract is not deployed. This one is capped at 7. A simulated `mintSoft7(address)` from the owner reverts with `MaxSupply()`.

## Supply

| | |
| --- | --- |
| Minted | 7 |
| `MAX_SUPPLY` | 7 |
| Contract owner | `0xe53bdb2118585d5B2cD06a117d3A036AFA70677a` |
| Token URI | `https://cdn.jsdelivr.net/gh/tigerwillca/reynard-soft7-sepolia@cacb53079b893f732ff106d3990c45044b5a26cc/meta/{id}.json` |
| Royalty | 750 bps (7.5%) to `0x64c00a1c2d354F66aD5660548098F7cA25CEeb38` |

`ownerOf` for tokens 1–7 succeeds. Token 0 and token 8 revert. No mint since the opening mint on 25 Sep 2026.

Since the 23 Nov read at block 121,535,985, one call landed: `setBaseURI` from the current owner on 29 Nov 2026 14:51 UTC, block 125,821,483, tx `0x5df93efc21748860da55e0012d5fe4d6c88dbe63f287a3c6f0adc296d3a15105`. It set the base URI in the table above. Logs from block 121,535,985 through this read contain that single event. Nothing has landed since block 125,821,483.

Tokens 1–7 on that pin return 200. They are Art slots 033–039. Species is Tiger for 1, 3, 5, and 7, and Fox / Reynard for 2, 4, and 6. Token 8 on that pin is still a 404.

`royaltyInfo` for a 1 ETH sale returns 0.075 ETH to the royalty router. `ROYALTY_BPS` is 750. The router holds 0 ETH. Its `vault()` is `0x6B0E22d322c967DFBDB57D027cE53D1D32F7711A`, which also holds 0 ETH. Both contracts were created successfully and have no later transactions, no logs, and no token transfers. `creator()` on the router is the contract owner. The split constants are 8,000 bps to the creator and 2,000 bps to the vault, of the royalty received.

## Holders

Six wallets hold the seven cards. `balanceOf` across those wallets sums to 7. The deployer and the contract owner hold none.

| Holder | Cards | Count |
| --- | --- | --- |
| `0x7c440909184FF4b45d96175ecCCdE4BD21901ab1` | 1, 7 | 2 |
| `0xd84E69Fa5a0975da11eDc9a9721CF893f7784BC6` | 2 | 1 |
| `0x49C1408183749BE16D3373a001FfB217B8e599d6` | 3 | 1 |
| `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045` (vitalik.eth) | 4 | 1 |
| `0x8D00caE604984076a09218B854686549663Fb427` | 5 | 1 |
| `0x76443F52feb3561aaA71A01300602eB0b052bd45` | 6 | 1 |

The two-card wallet is an EIP-7702 account delegated to SemiModularAccount7702 `0x77021100bD87b7008E5E1989d0eB38555d0d0000`. That wallet holds 2 of 7. Each of the other five holds 1 of 7.

The token 2 wallet again has EIP-7702 code, delegated to EIP7702StatelessDeleGator `0x63c0c19a282a1B52b07dD5a65b58948A07DAE32B`. On 23 Nov that code was empty. Token 2 has not moved. This RPC does not serve state before the last few hundred blocks, so the block that restored the delegation is not available here. That change was not a call to the Soft7 contract.

The contract owner is an EIP-7702 account delegated to the same SemiModularAccount7702. The owner still holds no cards.

Blockscout's token counter reads 10 holders. Its holder list has no next page and names these same six wallets. `ownerOf` matches that list.

No transfers since the deployer sent the cards out on 25 Sep 2026.

## Transactions

Blockscout's transaction list is complete (`next_page_params` is empty): **15 transactions, all successful**. That is the creation transaction plus 14 calls. The address counter reads 14 because it leaves out creation. It read 13 on 23 Nov. None reverted, and none of the three internal calls failed.

The only transaction since the 23 Nov report is the 29 Nov `setBaseURI` above. Its receipt status is success, and it did not raise an internal-transaction error.

Blockscout's balance cursor on the contract was block 137,974,416 while `coin_balance` stayed 0. That cursor moves without a new transfer.

## Next 77

The next wave is still week index 1: token ids **8–84**. Shells for that wave are in `metadata/wave-02/`, refreshed against this read. They have the collection description and an external URL, and they do not invent images or the five card traits. Mint stays closed (`deploy: false`). These files are not a base URI for the live supply-7 contract. The live pin still has metadata only for tokens 1–7.
