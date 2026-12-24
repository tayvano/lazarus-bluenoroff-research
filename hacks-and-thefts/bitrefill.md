# Bitrefill

Date:: 2026-03-01

Time:: 06:09

Amount Stolen:: $2,500,000

Tags:: 🍆

---

## Details

- Machine/infrax compromised

- Links back to Zach freeze and shit

- I need to finish this shit

- Initial access was a compromised employee laptop. A legacy credential was taken from it, which opened a snapshot containing production secrets, which then led to parts of the database and some hot wallets.

- Bitrefill first noticed odd purchasing patterns at suppliers: the attackers were abusing gift card stock and supply lines while also draining hot wallets.

- ~18,500 purchase records were accessed (emails, crypto payment addresses, IPs). ~1,000 of those had encrypted customer names, treated as exposed because the keys may have been taken too.

- Bitrefill attributes it to Lazarus / Bluenoroff based on MO, malware, onchain tracing, and reused IPs and email addresses. It did not disclose the amount lost. zeroShadow, SEAL, Recoveris, and fearsoff helped with the response.

- [Source: Bitrefill](https://x.com/bitrefill/status/2033931580352221656), 2026-03-17



## Further Reading

- https://www.reversinglabs.com/blog/graphalgo-campaign-respawned

- https://x.com/bitrefill/status/2033931580352221656

- https://www.theblock.co/news/regulation/2026-03-17-crypto-ecommerce-bitrefill-discloses-cyberattack-north-koreas-lazarus-potential-suspect-393974



## Onchain


- 0x4945ce2d1b5bd904cac839b7fdabafd19cab982b - Victim
- 0x5BA57cf91ba1c4048eAEF8f73439f1a1bEEBF7F5 - Victim
- 0xdb05638a1958a778b4b19a9f12240a458af195d4 - Victim
- 0xEB851CA94aD7aE1B1BD15D715C4653793587BF60 - Victim
- 7aF7DsL8h6axnpBErS1cW6b25z6XdJ2a2QoEjviwhHLZ - Victim
- 9H41N2VBuEm2WeaaJ5Brex6ZZm5RF3C9FrYvkUy4dAyC - Victim
- B81Wgxdu7o6Naj7k3zB5rqAX7VYnrpWoPN6FgmtHPYoA - Victim
- TCYKrY1ELRRrNuvzqbGQUAgomJ5xseWfZM - Victim
- TKUytGqw3VpSG1ZHbQmsmWKemM6vRniGfQ - Victim
- TVPvV1pTqdNaDZr8yS477Wd4PRJxYLN1mb - Victim

- bc1qerxmnxq9dyjpxc6lstyj6rymp8kje5qwca7gn2 - Direct Theft
- bc1q43ys6d9sn5v8ja0vnlgw6rf8c2skj97upt5d7d - Direct Theft
- 0x5a0128e21cb8dc515ab8c4e5079b1f0444e92763 - Direct Theft
- TKUytGqw3VpSG1ZHbQmsmWKemM6vRniGfQ - Direct Theft
- 7NtaHw4mSVZKjA5X15TBBm8EnuxAGQvJJ7L6bBMsqGt4 - Direct Theft
- 0xcba786fe9c3c734168e8af88fbfcd0a12afa9b94 - Theft

- TVfA8wz2quUvRvhqs8VtnCeMyV2VzFAW9R - Frozen




