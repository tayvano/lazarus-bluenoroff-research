# PolinRider

Amount Stolen:: $435,000 (total, approx)

G:: 559978




---

## Details

- PolinRider poisons the GitHub repos of real developers. From an infected machine it force-pushes malware into every repo the developer can write to, keeping the original author, message, and date so the history looks normal.

- Payloads sit in build configs (tailwind, postcss, next, hardhat, etc.), fake font files, and `.vscode/tasks.json` entries set to `runOn: folderOpen`. The loaders read their C2 address from blockchain transactions.

- It was first flagged publicly by OpenSourceMalware in March 2026. By November, Apiiro counted at least 7,609 infected repos across 2,330 accounts. Researchers link it to Contagious Interview.

- [Source: Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-polinrider-github-repo-poisoning-20261129/), 2026-11-29


## Further Reading

- https://labs.cloudsecurityalliance.org/research/csa-research-note-polinrider-github-repo-poisoning-20261129/

- https://socket.dev/blog/polinrider-north-korea-linked-supply-chain-campaign-expands

- https://socket.dev/blog/polinrider-github-packagist

- https://threats.wiz.io/all-incidents/polinrider-campaign-dprk-linked-supply-chain-attack-infects-github-repositories

- https://x.com/omeragoldberg/status/2052500464370123195


---



## Wildcat

Date:: 2026-04-27

G:: 559978


- https://github.com/laurenceday/wildcat-git-incident

- On 2026-04-27 between 17:55 and 18:05 UTC, a Wildcat developer's stolen GitHub credentials were used to force-push malware to seven Wildcat repos. Two were public: `v2-protocol` and `subgraph`.

- The developer's personal wallet was then drained of ~7,000 USDC. No user funds, live services, contracts, or multisig signers were affected.

- Wildcat attributes it to UNC5342 / Contagious Interview / Famous Chollima. The TRON address `TMfKQEd7TJJa5xNZJZ2Lep838vrzrs7mAP` also appears in Ransom-ISAC's October 2025 "Cross-Chain TxDataHiding" writeup.

## Onchain

- 0xb7bac48d903e1edd480ef4f35e05c34b29b330cb
- 0xacb7e6a3d417f9fc0aecd311a782f6ac2f7204c5
- 0x8c90895bb109f08a23e5309a5efb2c8dae3bd5f5
- 0xf7802c555063d88d7abbc6548da6e8156f69b65f
- 0x68d3cc8fce102d58b05767aee93b2b3fab8fe5a9
- 0xc665e1764bd3e2acdb75295a6f0348a9ef32f3c4
- 0x57a3cc79c09fa7ef6bb3e0b8ab86d93b7ac3e5df
- 0x8f87ac50fb411a0c6da1426fc0e2e4a7955d71a7
- TWjSNxQLnxmqC32abnvYmmYM1KFoGYsFuD
- TMfKQEd7TJJa5xNZJZ2Lep838vrzrs7mAP





---


## Chaos Labs

Date:: 2026-05-01

- Chaos Labs says the attack only reached operational wallets used for routine onchain operations, and that its oracle network was never breached. It rotated all keys.

- It says authorities and responders described the activity as consistent with a nation-state attack. The post doesn't name DPRK, PolinRider, or an amount.

- [Source: Omer Goldberg](https://x.com/omeragoldberg/status/2052500464370123195), 2026-05-07

- 0x5d49dbcdd300aecc2c311cfb56593e71c445d60d - Victim
- 0x5c76d66c2a4a9e59d78f7d7011731bb70b364894
- 0xa2a75047ccc6983d59818711814eb097f954bfc0
- 0x5386dbfa9ad6347a2f0671f96ff2e117d34a27be
- 0x82c2d3fef6015cd393827ddb683bab6df7f1145d
- 0xf7802c555063d88d7abbc6548da6e8156f69b65f





---



## Thefts from Various Individuals

- 0x7b2681c106d5eaad08ca2c40125e371cc78c0400 - 2026-02-04 - roheat.eth ($104k)

- 0x98be2d130beae52c0184c580a5fb0ab09e195c0e - 2026-03-26 - geoffm.eth ($17k)

- 0x86a7331c4438af76e65b245c383bb9af23f0458c - 2026-05-26 - samwalker505.eth, binzy.eth, arkenrealms.eth ($16k)

- 0x9ebd9675f9b1e10762421dc5559cffd931e3cf8d - 2026-05-26 - samwalker505.eth, binzy.eth, arkenrealms.eth ($16k)

- 0x877afce8f2e31d70f86b98ac9d07dd8ce086b72c - 2026-05-26 - samwalker505.eth, binzy.eth, arkenrealms.eth ($16k)

- 0xf7802c555063d88d7abbc6548da6e8156f69b65f







---




## Misc Onchain + Indicators

- 0x4e624e28de52a2d2bc622c40422f35a8d773c100
- TBsA8qHoFDafdbtvXDM8BGr8ScwbbZFQg9

- 62.33.223.164 (TTK)


