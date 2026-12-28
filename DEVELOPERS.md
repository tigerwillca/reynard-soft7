# Developers

This branch is the 28 Dec 2026 read of the live supply-7 collection, the Soft7 77 genesis collection, and the unpainted metadata for the 777-card plan's next 77 token ids. There is no contract source, no landing page, and no generator script in this tree. `reports/2026-12-28-onchain-status.md` is the chain snapshot. `metadata/wave-02/` is the file set that snapshot refreshed.

Commit `5ce617e` (28 Dec 2026) is the data commit this page documents. The 21 Dec read is on branch `cursor/soft7-weekly-status-and-mint-prep-c7df` (commit `6ba165f`) and is not in this tree.

## Files

| Path | What it is |
| --- | --- |
| `reports/2026-12-28-onchain-status.md` | Read at Robinhood Chain block 148,459,306 (2026-12-28 16:04 UTC), chain ID 4663. |
| `metadata/wave-02/manifest.json` | Bounds, mint lock, and the block the shells were refreshed against. |
| `metadata/wave-02/8.json`–`84.json` | One shell per token id. 77 files. Ids 0–7 and 85 onward are absent. |

Three collections show up in that report:

| Collection | Address | Cap | Role on this branch |
| --- | --- | --- | --- |
| Reynard Soft7 (`SOFT7`) | `0x73D7b2611509C14078e16f572bE5aC7D91879DC2` | 7 | Live 7-card drop. Verified source `SoftReynard7RH`, solc 0.8.24, verified 8 Oct 2026. |
| Soft7 77 (`SOFT77`) | `0x5db625c49b2a9DD40464069fc16B9a2f3B11bF3d` | 77 | Separate genesis collection. Verified source `Soft7Seventy7`, solc 0.8.24, verified 26 Nov 2026. |
| 777-card `Soft7MascotCards` | none | 777 | The report records this build as undeployed. |

A simulated `mintSoft7(address)` on the supply-7 contract from its owner reverts with `MaxSupply()`. A simulated `mintTo` on Soft7 77 from its owner reverts with `SupplyExceeded()`.

## Shells

Every file from `8.json` through `84.json` is the same document, with the id in the name. Keys are `name`, `description`, `external_url`, in that order, two-space indent, and a trailing newline. `image` and `attributes` are absent. `manifest.json` lists those two keys under `missing`.

```json
{
  "name": "Reynard Soft7 #8",
  "description": "reynard-soft7 mascot cards on robinhood chain. ten percent of every mint routes back to soft7 holders proportional to what they hold. stake your card, feed the treasury, pull when you're ready.",
  "external_url": "https://tigerwillca.github.io/"
}
```

`84.json` changes only the name, to `Reynard Soft7 #84`. The description is the same 77 times. That lowercase mint sentence is the shell copy. The live 7-card pin, in the next section, serves a different description for tokens 1–7. Soft7 77 serves a third description, on IPFS.

The 77 shell bodies on this commit match the 21 Dec tree byte for byte, including each `name`. The 28 Dec commit does not repaint them.

These ids overlap Soft7 77's minted range. Soft7 77 already uses ids 1–77. The shells here are ids 8–84 for the undeployed 777-card plan. Keep the two ranges on their own contracts.

## Manifest

| Field | Value on this read | Use |
| --- | --- | --- |
| `wave` | `2` | The directory is `metadata/wave-02/`. |
| `weekIndex` | `1` | The status report calls ids 8–84 week index 1. |
| `tokenIdFrom` / `tokenIdTo` | `8` / `84` | Inclusive. `count` is 77. |
| `chainId` | `4663` | Robinhood Chain. |
| `mint` | `"closed"` | |
| `deploy` | `false` | Leave this false. This folder stays off both live contracts. |
| `prepared` | `"2026-12-28"` | Date this manifest was stamped. |
| `liveContract` | `0x73D7b2611509C14078e16f572bE5aC7D91879DC2` | The supply-7 contract. Soft7 77 is absent from the manifest. |
| `liveMaxSupply` | `7` | |
| `observedBlock` | `148459306` | Same block as the status report. |
| `missing` | `image`, `attributes` | Left out of every shell on purpose. |

The manifest note is the working rule: shells only, images and the five card traits stay unpainted, mint stays closed, and the live supply-7 contract stays on its current pin. The note also says the live pin still has metadata only for tokens 1–7. This branch names the five traits only as missing. The trait names themselves are absent from this tree.

`wave` is 2 and `weekIndex` is 1 on the same object. The directory name follows `wave`. The status report's "week index 1" follows `weekIndex`. The token range is 8–84 in both fields. Keep both numbers when you edit the manifest.

## Live 7-card pin

The 28 Dec report records this `tokenURI` pattern, and a fetch of the pin on 28 Dec 2026 still returned it for tokens 1–7:

`https://cdn.jsdelivr.net/gh/tigerwillca/reynard-soft7-sepolia@cacb53079b893f732ff106d3990c45044b5a26cc/meta/{id}.json`

Tokens 1–7 returned 200. Token 8 returned 404, body `Couldn't find the requested file /meta/8.json in tigerwillca/reynard-soft7-sepolia.` Token 1 on that pin:

```json
{
  "name": "Reynard Soft7 #1 (Art 033)",
  "description": "Reynard Soft7 on Robinhood Chain mainnet. SoftReynard7 card from The Seventh Gate. Art slot 033. Supply 7. Secondary sales pay a 7.5% creator fee; an on-chain 1.5% holder share for Soft7 tokens 1-7 is set up and scheduled.",
  "image": "https://cdn.jsdelivr.net/gh/tigerwillca/reynard-soft7-sepolia@ae7d304699989b945bfe8c0f4225f3a7fc952f83/images/033.jpg",
  "external_url": "https://tigerwillca.github.io/",
  "attributes": [
    { "trait_type": "Art Slot", "value": "033" },
    { "trait_type": "Species", "value": "Tiger" },
    { "trait_type": "Network", "value": "Robinhood Chain" },
    { "trait_type": "Chain ID", "value": "4663" },
    { "trait_type": "Drop", "value": "Soft7" }
  ]
}
```

Art slots on the pin are 033–039 for tokens 1–7. Species is Tiger for 1, 3, 5, and 7, and Fox / Reynard for 2, 4, and 6. Each `image` is a jpg on commit `ae7d304699989b945bfe8c0f4225f3a7fc952f83`, a separate pin from the metadata commit. Those seven image URLs returned 200 on 28 Dec 2026. `external_url` is the field the shells share with that document.

The previous pin, still reachable, is `bc36925184867284c4b82bb47ded26b802aae1b6`. Token 1 on that older pin still says `1.5% of the sale price is paid quarterly on-chain to holders of Soft7 tokens 1-7.` The current pin replaces that clause with `an on-chain 1.5% holder share for Soft7 tokens 1-7 is set up and scheduled.` Names, art slots, species, images, and `external_url` match across the two pins.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  https://cdn.jsdelivr.net/gh/tigerwillca/reynard-soft7-sepolia@cacb53079b893f732ff106d3990c45044b5a26cc/meta/1.json
curl -sS -o /dev/null -w '%{http_code}\n' \
  https://cdn.jsdelivr.net/gh/tigerwillca/reynard-soft7-sepolia@cacb53079b893f732ff106d3990c45044b5a26cc/meta/8.json
```

A base URI pointed at `metadata/wave-02/` would publish shells for 8–84 and would have no file for tokens 1–7. `deploy` stays `false`.

The 28 Dec check was the jsDelivr metadata pin and the seven image URLs. Holder and transaction figures below are the 28 Dec report, at block 148,459,306. They were not re-read after that report.

## Soft7 77 metadata

The 28 Dec report records Soft7 77 `baseURI` as:

`ipfs://bafybeid3jwdjikjrs6qlsruvvlzjgjj5oksdzdu6hsm632qarnks2mobsy/`

Verified source `Soft7Seventy7` builds `tokenURI` as `baseURI + id + ".json"`. Token 1 is therefore `.../1.json`. A 28 Dec 2026 fetch through `https://gateway.pinata.cloud/ipfs/` returned 200 for `1.json`, `2.json`, `76.json`, and `77.json`. Bare `1` and `77` returned 404. `78.json` returned 404, body `no link named "78.json"`. Other public gateways tried the same afternoon (`ipfs.io`, `dweb.link`, `nftstorage.link`, `w3s.link`) returned 429.

Token 1 on that pin:

```json
{
  "name": "Tiger Will CA",
  "description": "Fox Wizard 77 by Shaffer Network. 77 painted fox and tiger wizards, each with a glowing circle potion and the embossed 777 seal. Robinhood Chain (chain ID 4663). Built on Robinhood Chain, not a Robinhood product.",
  "image": "ipfs://bafybeiaa7jybuiju3tjlrvahhhjqzflpomudkdmlmzv2yr3f3vyib2gteu/1.png",
  "attributes": [
    { "trait_type": "Circle", "value": "Crown Circle" },
    { "trait_type": "Level", "value": 4, "display_type": "number" },
    { "trait_type": "Eyes", "value": "Amethyst" },
    { "trait_type": "Potion", "value": "Yellow" },
    { "trait_type": "Pose", "value": "Crouch" },
    { "trait_type": "War Paint", "value": "Purple mask" },
    { "trait_type": "Role", "value": "Mascot" },
    { "trait_type": "Honor", "value": "Metatron" },
    { "trait_type": "Amulet", "value": "Metatron's Cube (violet)" }
  ]
}
```

Token 77 is named `Fox Wizard #077`. Its image is `ipfs://bafybeiaa7jybuiju3tjlrvahhhjqzflpomudkdmlmzv2yr3f3vyib2gteu/77.png`. The same description string is on tokens 1, 2, 76, and 77. Keys are `name`, `description`, `image`, `attributes`. `external_url` is absent. Attribute sets differ by token: token 1 carries `Role`, `Honor`, and `Amulet`; token 77 carries `Species`, `Robe`, and `Accessory`. The image CIDs for `1.png` and `77.png` returned 200 as `image/png` on 28 Dec 2026.

`metadataFrozen` is false, so `setBaseURI` still works until `freezeMetadata()`. Royalty on a 1 ETH sale is 0.075 ETH to the creator. `MAX_ROYALTY_BPS` is 1000.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  https://gateway.pinata.cloud/ipfs/bafybeid3jwdjikjrs6qlsruvvlzjgjj5oksdzdu6hsm632qarnks2mobsy/1.json
curl -sS -o /dev/null -w '%{http_code}\n' \
  https://gateway.pinata.cloud/ipfs/bafybeid3jwdjikjrs6qlsruvvlzjgjj5oksdzdu6hsm632qarnks2mobsy/78.json
```

`metadata/wave-02/` uses a different name, description, and key set. Soft7 77 is already minted out at 77, and its pin already serves painted files for ids 1–77.

## What the 28 Dec refresh changed

Against the 21 Dec tree, the 77 shell bodies are unchanged. The 28 Dec commit stamps `prepared` to `2026-12-28` and `observedBlock` to `148459306`, and replaces `reports/2026-12-21-onchain-status.md` with `reports/2026-12-28-onchain-status.md`. The 21 Dec tree is not on this branch.

The report text moves the comparison point from the 14 Dec read (block 137,977,294) to the 21 Dec read (block 143,443,841). Supply, holders, royalty, the 29 Nov `setBaseURI`, and the transaction count on the supply-7 contract are the same sentences otherwise. The balance cursor moved from block 142,734,981 to block 148,457,525 while `coin_balance` stayed 0.

New sentences versus 21 Dec:

- Soft7 77 is live at `0x5db625c49b2a9DD40464069fc16B9a2f3B11bF3d`, minted out at 77, and held by creator `0x0D8F0D55a27899F0CBE93C22c2414c4669c9ACbD`.
- Seven Doors, named on [the public Soft7 page](https://tigerwillca.github.io/soft7/), is `0x96caDabAF413CfcE9ad6099b20b4099170958E6B`. The report records it as unverified. Sourcify on 28 Dec 2026 returned no match for that address.
- The token 2 wallet still holds token 2. Its EIP-7702 delegation is now SemiModularAccount7702 `0x77021100bD87b7008E5E1989d0eB38555d0d0000`. On 21 Dec it was delegated to EIP7702StatelessDeleGator `0x63c0c19a282a1B52b07dD5a65b58948A07DAE32B`.
- The next-wave paragraph now says Soft7 77 is already minted out at 77. `metadata/wave-02/` stays the undeployed 777-card shells, with Soft7 77 metadata on its own IPFS pin.

Sentences the 28 Dec report keeps from the 21 Dec report for the supply-7 contract:

- Verified source is `SoftReynard7RH`, solc 0.8.24, verified 8 Oct 2026.
- A simulated `mintSoft7(address)` from the owner reverts with `MaxSupply()`.
- The live token URI is the `cacb5307…` pin set by `setBaseURI` on 29 Nov 2026 14:51 UTC, block 125,821,483, tx `0x5df93efc21748860da55e0012d5fe4d6c88dbe63f287a3c6f0adc296d3a15105`.
- The royalty receiver is named as the royalty router `0x64c00a1c2d354F66aD5660548098F7cA25CEeb38`. Its `vault()` is `0x6B0E22d322c967DFBDB57D027cE53D1D32F7711A`. Both hold 0 ETH. `creator()` on the router is the contract owner. The split constants are 8,000 bps to the creator and 2,000 bps to the vault, of the royalty received.

A separate weekly note the same afternoon, on branch `cursor/soft7-weekly-audit-report-b11e`, used block 148,457,432 (16:01 UTC) and compared with the 21 Dec weekly note at block 143,444,452. That note is not in this tree. It records the same supply of 7, the same six holders, the same newest call, and the same `cacb5307…` token URI. It also names the giveback vault `0x6B0E22d322c967DFBDB57D027cE53D1D32F7711A`. It records that the router and the vault each still have only a creation transaction and hold 0 ETH. That note covers the supply-7 collection. Soft7 77, Seven Doors, and the token 2 delegation change are in the 28 Dec status report.

## Snapshot the report locks

### Live 7

| | |
| --- | --- |
| Minted / `MAX_SUPPLY` | 7 / 7 |
| Owner | `0xe53bdb2118585d5B2cD06a117d3A036AFA70677a` |
| Royalty | 750 bps to `0x64c00a1c2d354F66aD5660548098F7cA25CEeb38` |
| `royaltyInfo` of 1 ETH | 0.075 ETH |
| Royalty router balance | 0 ETH |
| Giveback vault | `0x6B0E22d322c967DFBDB57D027cE53D1D32F7711A`, 0 ETH |
| Contract `coin_balance` | 0. Balance cursor was block 148,457,525. |
| `ownerOf` 1–7 | succeeds |
| `ownerOf` 0 and 8 | revert |
| Last contract call | `setBaseURI`, 29 Nov 2026 14:51 UTC, block 125,821,483 |
| Transactions | 15, all successful. Logs since block 143,443,841 are empty. |

The owner is an EIP-7702 account delegated to SemiModularAccount7702 `0x77021100bD87b7008E5E1989d0eB38555d0d0000`. The owner holds no cards. The deployer holds none.

| Holder | Cards | Count |
| --- | --- | --- |
| `0x7c440909184FF4b45d96175ecCCdE4BD21901ab1` | 1, 7 | 2 |
| `0xd84E69Fa5a0975da11eDc9a9721CF893f7784BC6` | 2 | 1 |
| `0x49C1408183749BE16D3373a001FfB217B8e599d6` | 3 | 1 |
| `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045` (vitalik.eth) | 4 | 1 |
| `0x8D00caE604984076a09218B854686549663Fb427` | 5 | 1 |
| `0x76443F52feb3561aaA71A01300602eB0b052bd45` | 6 | 1 |

The two-card wallet is delegated to the same SemiModularAccount7702. `balanceOf` across the six wallets sums to 7. No transfer since the deployer sent the cards out on 25 Sep 2026.

### Soft7 77

| | |
| --- | --- |
| Minted / `MAX_SUPPLY` | 77 / 77 |
| Creator / sole holder | `0x0D8F0D55a27899F0CBE93C22c2414c4669c9ACbD` |
| `ownerOf` 1–77 | that creator |
| `ownerOf` 78 | reverts |
| Base URI | `ipfs://bafybeid3jwdjikjrs6qlsruvvlzjgjj5oksdzdu6hsm632qarnks2mobsy/` |
| `tokenURI` | base URI + id + `.json` |
| `metadataFrozen` | false |
| Royalty of 1 ETH | 0.075 ETH to the creator |
| Transactions | 3, all successful, all on 26 Nov 2026: creation, `mintTo` of 1, `mintTo` of 76 |
| Token transfers after mint | none. The 77 cards have not moved. |

Seven Doors owner is recorded as the same `77a` wallet. In this report that suffix matches the supply-7 owner `0xe53bdb2118585d5B2cD06a117d3A036AFA70677a`. Soft7 77's creator is the other address above. `phase()` is 1. `currentRound()` is 2. Blockscout lists 7 successful transactions. The newest is an owner call on 24 Dec 2026 19:41 UTC, block 145,876,643, tx `0xa1edd0e9bb50c033903476d4bc6dcbd62410118a1b5174de869937d1b91f5ad5`, selector `0xe881ebef`. That call landed after the 21 Dec read.

## When the counts disagree

| What you see | What the 28 Dec report recorded |
| --- | --- |
| Blockscout token counter says 10 holders on the supply-7 contract | The holder list has no next page and names the six wallets above. `ownerOf` matches that list. |
| Blockscout address counter says 14 transactions on the supply-7 contract | The transaction list is complete (`next_page_params` empty) at 15. The address counter leaves out the creation transaction. None reverted. None of the three internal calls failed. |
| The supply-7 balance cursor moved | Cursor block 148,457,525, `coin_balance` still 0. The cursor moves without a new transfer. No contract call has landed since `setBaseURI` at block 125,821,483. |
| Token 2 looks like an ordinary account | Its code on this read is EIP-7702, delegated to SemiModularAccount7702 `0x77021100bD87b7008E5E1989d0eB38555d0d0000`. On 21 Dec it was delegated to EIP7702StatelessDeleGator. The card did not move. |
| An older supply-7 token URI still resolves | Pin `bc36925184867284c4b82bb47ded26b802aae1b6` still returns tokens 1–7. The live base URI is the `cacb5307…` pin from the 29 Nov `setBaseURI`. |
| A shell contains `image` or `attributes` | `missing` names those keys. The 77 bodies on this commit leave them out. |
| `wave` is 2 while `weekIndex` is 1 | Both are stored. Directory `wave-02` follows `wave`. The report's week index follows `weekIndex`. The id range is 8–84 either way. |
| The supply-7 pin description mentions a 7.5% creator fee | That sentence is on the painted pin for tokens 1–7. The shells in this folder use the lowercase mint sentence and have no `image`. |
| Soft7 77 `tokenURI` looks like a bare id | Verified source appends `.json`. `1.json` returned 200 on 28 Dec 2026. Bare `1` returned 404 on the Pinata gateway. |
| Blockscout holder counter on Soft7 77 reads 2 | `ownerOf` and the holder list show 1 wallet, the creator. |
| Blockscout address counter on Soft7 77 reads 2 | The report lists 3 transactions: creation plus two `mintTo` calls. The address counter leaves out creation. |
| Wave-02 ids 8–84 look like Soft7 77 seats | Soft7 77 already minted ids 1–77 to its creator. Wave-02 is the undeployed 777-card plan's next 77 shells. |
| Seven Doors owner is called the `77a` wallet | That suffix matches the supply-7 owner. Soft7 77's creator ends in `ACbD`. |
