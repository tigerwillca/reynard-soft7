# Soft7 status — 28 Dec 2026

Read at Robinhood Chain block **148,459,306** (2026-12-28 16:04 UTC), chain ID **4663**.

The live 7-card collection is `0x73D7b2611509C14078e16f572bE5aC7D91879DC2` (Reynard Soft7, SOFT7). Verified source is `SoftReynard7RH`, solc 0.8.24, verified 8 Oct 2026. That contract is capped at 7. A simulated `mintSoft7(address)` from the owner reverts with `MaxSupply()`.

A separate genesis collection, Soft7 77 (`SOFT77`), is live at `0x5db625c49b2a9DD40464069fc16B9a2f3B11bF3d`. The 777-card `Soft7MascotCards` build is not deployed.

## Supply — live 7

| | |
| --- | --- |
| Minted | 7 |
| `MAX_SUPPLY` | 7 |
| Contract owner | `0xe53bdb2118585d5B2cD06a117d3A036AFA70677a` |
| Token URI | `https://cdn.jsdelivr.net/gh/tigerwillca/reynard-soft7-sepolia@cacb53079b893f732ff106d3990c45044b5a26cc/meta/{id}.json` |
| Royalty | 750 bps (7.5%) to `0x64c00a1c2d354F66aD5660548098F7cA25CEeb38` |

`ownerOf` for tokens 1–7 succeeds. Token 0 and token 8 revert. No mint since the opening mint on 25 Sep 2026.

Since the 21 Dec read at block 143,443,841, no call has landed on this contract. `eth_getLogs` from that block through this read returned 0 events. The newest call is still `setBaseURI` from the current owner on 29 Nov 2026 14:51 UTC, block 125,821,483, tx `0x5df93efc21748860da55e0012d5fe4d6c88dbe63f287a3c6f0adc296d3a15105`.

Tokens 1–7 on that pin return 200. They are Art slots 033–039. Species is Tiger for 1, 3, 5, and 7, and Fox / Reynard for 2, 4, and 6. Token 8 on that pin is still a 404.

`royaltyInfo` for a 1 ETH sale returns 0.075 ETH to the royalty router. `ROYALTY_BPS` is 750. The router holds 0 ETH. Its `vault()` is `0x6B0E22d322c967DFBDB57D027cE53D1D32F7711A`, which also holds 0 ETH. Both contracts were created successfully and have no later transactions, no logs, and no token transfers. `creator()` on the router is the contract owner. The split constants are 8,000 bps to the creator and 2,000 bps to the vault, of the royalty received.

## Holders — live 7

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

The token 2 wallet still holds token 2. Its EIP-7702 delegation is now the same SemiModularAccount7702. On 21 Dec it was delegated to EIP7702StatelessDeleGator `0x63c0c19a282a1B52b07dD5a65b58948A07DAE32B`.

The contract owner is an EIP-7702 account delegated to the same SemiModularAccount7702. The owner still holds no cards.

Blockscout's token counter reads 10 holders. Its holder list has no next page and names these same six wallets. `ownerOf` matches that list.

No transfers since the deployer sent the cards out on 25 Sep 2026.

## Transactions — live 7

Blockscout's transaction list is complete (`next_page_params` is empty): **15 transactions, all successful**. That is the creation transaction plus 14 calls. The address counter reads 14 because it leaves out creation. None reverted, and none of the three internal calls failed.

No transaction has landed since the 21 Dec report. The newest call is still the 29 Nov `setBaseURI` above. Its receipt status is success, and it did not raise an internal-transaction error.

Blockscout's balance cursor on the contract was block 148,457,525 while `coin_balance` stayed 0. That cursor moves without a new transfer.

## Soft7 77 genesis

`0x5db625c49b2a9DD40464069fc16B9a2f3B11bF3d` (Soft7 77, SOFT77). Verified source is `Soft7Seventy7`, solc 0.8.24, verified 26 Nov 2026. `totalSupply`, `totalMinted`, and `MAX_SUPPLY` are 77. `ownerOf` for tokens 1–77 all return the creator `0x0D8F0D55a27899F0CBE93C22c2414c4669c9ACbD`. Token 78 reverts. One wallet holds all 77. A simulated `mintTo` from that owner reverts with `SupplyExceeded()`.

The base URI is `ipfs://bafybeid3jwdjikjrs6qlsruvvlzjgjj5oksdzdu6hsm632qarnks2mobsy/`. Token 1 and token 77 metadata on that pin return 200. Token 78 is a 404. `metadataFrozen` is false. Royalty on a 1 ETH sale is 0.075 ETH to the creator. `MAX_ROYALTY_BPS` is 1000.

Blockscout lists 3 transactions, all successful: creation, `mintTo` of 1, and `mintTo` of 76, all on 26 Nov 2026. The address counter reads 2 because it leaves out creation. Token-transfer list is empty. No logs on this contract since block 143,443,841. Blockscout's holder counter reads 2; `ownerOf` and the holder list show 1 wallet.

Seven Doors, the claim contract named on the public Soft7 page, is `0x96caDabAF413CfcE9ad6099b20b4099170958E6B`. It is unverified. Owner is the same `77a` wallet. `phase()` is 1. `currentRound()` is 2. Blockscout lists 7 transactions, all successful. The newest is an owner call on 24 Dec 2026 19:41 UTC, block 145,876,643, tx `0xa1edd0e9bb50c033903476d4bc6dcbd62410118a1b5174de869937d1b91f5ad5`, selector `0xe881ebef`. That call landed after the 21 Dec read. The 77 genesis cards have not moved.

## Next 77

The next wave on the 777-card plan is still week index 1: token ids **8–84**. Shells for that wave are in `metadata/wave-02/`, refreshed against this read. They have the collection description and an external URL, and they do not invent images or the five card traits. Mint stays closed (`deploy: false`). These files are not a base URI for the live supply-7 contract. The live 7-card pin still has metadata only for tokens 1–7. Soft7 77 is already minted out at 77, so this folder is not metadata for that genesis contract.
