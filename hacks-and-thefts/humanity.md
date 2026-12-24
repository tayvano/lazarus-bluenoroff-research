# Incident 1

Date:: 2026-03-17

Amount Stolen:: $1,250,000

Tags:: ✉️

G:: 492863

## Onchain

- 0xbc1c8112d26644b6c9458ed14363edced7ce4e4c
- 0xa1b04b19bfa95ef72c631f50d164e5fa87a60b5b
- 0xcec15d41b4018ae8fdad4438b9d9bc6bb9d89a65
- 0x8c4dcd987d035b81411b9c4ee6c18599c117be4e
- 0x486842c7d2f49fdb069d69b16b868211bcb5e65b
- 0xcdc8650d11c29752f18a05391dea22b660935307
- 0xfee7240e26b6ef5c0f1f69d3fc59eb47ac49b073
- 0x2047e67b906e3abf0ccd860c4bf940e87e4c3fbb
- tomoyuki.kavvazoe@gmail.com
- 79.127.160[.]198
- 85.203.39[.]230
- 146.70.195[.]44
- 165.231.183[.]6



---

# Incident 2: Humanity

Date:: 2026-06-09

Amount Stolen:: $36,000,000

Tags:: ✉️

G:: 529676


## Details

> Last night, June 8, the H token was hit by a coordinated attack across Ethereum and BSC. While we’re still investigating this incident, we want to be transparent with our community about what happened.

> As of right now, ~$36M+ has been stolen across both chains and dumped. This was a result of a breach that happened after an employee’s laptop was compromised.

> Three of six Gnosis Safe owner keys controlling the Hyperlane bridge ProxyAdmin were compromised. The attacker used these to transfer ProxyAdmin ownership to their own wallet, then upgraded the bridge contract to a malicious implementation and swept ~141.2M H in a single transaction.

> Three of five BSC Safe owner keys were also compromised. The attacker performed the same ProxyAdmin seizure on BSC, deployed a malicious implementation with an unlimited mint function, and minted 200,000,005 H in two tranches directly to their wallet.

> We’ve now halted all deposits and withdrawals to the affected bridges and are working with all related parties, including exchanges, to minimize the damage. Further to our internal investigation, we’re also working closely with the police to investigate this incident and recover some of the stolen funds.

> People in this community worked hard for what they hold here, and we feel the weight of that. We want to apologize for what has happened and thank you for your patience, messages, and for sticking with us.

- https://humanityprotocol.notion.site/H-Token-Incident-Update-37ab0ec467a781d7af06e7dcedd66852

- https://x.com/Humanityprot/status/2064281691016048761

### Quantstamp Investigation

- Entry was a phishing email impersonating Bithumb, sent to two people at Humanity. A director clicked and downloaded the attachment on 2026-06-05 02:00 UTC on a Windows machine.

- The attacker copied the MetaMask extension store and the private keys on that machine. That one device held the Ethereum account key, three BSC Safe signer keys, and ~150 operational wallets.

- The hidden `GuestUser` profile was created 2026-06-07 16:56 UTC. The onchain attack ran for ~8 hours on 2026-06-08. Neither Sophos nor Windows Defender caught anything.

- Quantstamp calls the Hancom-signed loader characteristic of DPRK intrusions. The summary doesn't name a group.

- Indicators:
  - `celuweb[.]com`
  - `Bithumb_Circulating_Supply_Lockup_Schedule.zip`
  - `hncagent.exe` (loader, signed with a South Korean Hancom certificate)
  - `SETALLBROWSERINFO_260209.EXE`
  - `nissrvs.exe` + `nissrvsu.exe` (posing as Microsoft Defender)
  - Stas'm RDP Wrapper

- The phishing links use the same skimresources redirect ID (`71026X1587439`) and the same `/wp-includes/js/common/inc/` path as the [2026-03-19](#2026-03-19) lure below.

- [Source: Quantstamp](https://www.humanity.org/hincidentupdate), 2026-06-11


### After the Hack

- On 2026-06-27 funds from this theft commingled with funds from the [KelpDAO](./layerzero-kelpdao.md) theft, in tx `5d31655a905b1b39ce1a477268b5084cc821157371860b792e60a3fa4aa24931`. ZachXBT says this suggests a possible overlap between the attackers and rules out the insider theory.

- [Source: ZachXBT](https://t.me/investigations/347), 2026-06-27

- The old H token was sunset on all chains. A new one was airdropped 1:1 from a snapshot taken at 2026-06-08 17:25:35 UTC, leaving out attacker addresses.

- [Source: Humanity](https://x.com/Humanityprot/status/2066825020530127313), 2026-06-16


## Further Reading

- https://www.humanity.org/hincidentupdate

- https://drive.google.com/file/d/1QgZvK6GiyrC3XEwe_H8FIU4rMQzJMzXP/view (full Quantstamp report)

- https://x.com/Humanityprot/status/2066825020530127313

- https://t.me/investigations/347

- https://t.me/specterinvestigation/201

- https://cointelegraph.com/news/humanity-protocol-hack-linked-north-korean-actors-quantstamp

- https://rekt.news/humanity-protocol-rekt



## Onchain

- 0x576412843c35af26a16cff903363f6dc429f8a2a - Victim ETH Gnosis Safe
- 0x2F41C9Bc3Ffb0D60358533e7d3D8B39B37C4D2D9 - Victim BSC Gnosis Safe
- 0x0fD9C51999aE46A0e1b21A235E0a529BbCC4612a - Victim Admin EOA
- 0xA44EbEbb23AB0E6421f1D3Db7BA10F85A705e732 - Victim ETH Signer 1
- 0x7ed451069fd7cCc22210AcA96c8c67a3D659a40b - Victim ETH Signer 2
- 0xD4ea14E59C0a676604a9E0b3262368cE975f0f0c - Victim ETH Signer 3
- 0x6097EE387A4eDA25A3C706ffef53B6ac86Eb38Ef - Victim BSC Signer 1
- 0x114f26E173004511A8727702e9442D14EEe4a607 - Victim BSC Signer 2
- 0xB4Dc63CBB16Fcd99cAEf624bA954990C73A69341 - Victim BSC Signer 3
- 0xb13d0532bF30D465447bfA5244492fF826F9A3CD - Victim Reported by Team
- 0x805e426cD99367e57C11cFEe89cD6DE3544D1580 - Victim Reported by Team
- 0x4f3be262D1358A82b468CF81bfc5A9cC32Cf9875 - Victim Reported by Team
- 0x44F161aE29361E332dEA039DFA2F404E0bC5B5Cc - Victim Compromised
- 0xd73Cd1117646625FFE23a55860035aC62fa8720D - Victim Attacker Owned
- 0xbb0034e7d417479813026fb6a73890214a31b0da - Victim Bridge Deployer
- 0xe943dbD064Ec283bDc95c39FaEE6184E9D26d026 - Victim
- 0xaAf1B5F0Bc3C404036dd40ea6d432A2E6cB07E30 - Victim
- 0xbaAb7211438F33bE0344d57978C7571f2d797ab2 - Victim
- 0x36B259F558011CBfc4873a3e55fd5e5fdDD31ec5 - Victim
- 0x99B51766c1b1E52fD308490Eba4d9f73D0D984bC - Victim
- 0x91844A3C6BDA5B1c1f663e2280F99896efe06F42 - Victim 
- 0x9613868cac6e7a30bf959b8e16620ada543212d9 - Victim
- 0xcd8e2b522389a9d50a3bf75d571b3c02baebd415 - Victim
- 0x049365e8425a1d3bf94b3dde3be513e8eb1e95cf - Victim
- 0xf05755e36ff80251ecd2737132e7bb79daab7f6f - Victim
- 0x66077731abd7f5d8a0717fa7251ab52a10ae1b09 - Victim
- 0x08580f463176f7bd339fd72f1c3611cdf3793dca - Victim
- 0xf4b9095af729fe372578aebf70a0bdadcab36205 - Victim

- 0xd18cdc9f07733ca207e9977879c51e22e9b57fcb - Theft Attacker Deployed
- 0xD1ea823D421E0c829ee11F772AF487fd352678EA - Theft Primary
- 0x36560d6aC2004e1BB483e77b791E905dd4F5E672 - Theft Holding
- 0x59Eff548CD9BcfBc169B6340f734e442c764A814 - Theft Holding
- 0xf3590Fc0D591A3868e19b9A200A85165592f9734 - Theft Holding 2026-06-23
- 0x6Aa22CB8420E94Fc2119364b4c7885710aE753bB - Theft Receives Ownership on BSC
- 0x4dd6288307661bbf0b1785b531dbad3fac8c909d - Theft
- 0x9e995952eF7665B243eeEF0693acD7FEd7150504 - Theft Theft/Laundry
- 0x1dfe5cF3ED5a0AC82FDD0bFCdaC7B6C6323f844a - Theft
- 0xAf2a4989922299EB14A29E332dad1012A8aaD3A0 - Theft
- 0xee4b6b8967aa947ac3aef540ee07ea6099c566f7 - Theft
- 0x456cb73b35022e4b524e5510807776453d984aef - Theft
- https://etherscan.io/tx/0xf29b6b0b80fb82b30139573e7f1d2c40c202afa4087dc5918ba1263987bdef4b - Attack transfer admin
- https://etherscan.io/tx/0xa665998ca9a2fcfe66d687647edede62c7acd554c7d35ea13c93788b8a129e5b - Attack upgrade bridge
- https://etherscan.io/tx/0xa665998ca9a2fcfe66d687647edede62c7acd554c7d35ea13c93788b8a129e5b - Attack primary drain
- https://bscscan.com/tx/0x56a150859637e453679d833bbff0d1bdfe9b8a288ca1e7190b678940dd7208f3 - Attack Mint

- 0xf936315c4118d91129b4e2ee29815a97fca2dc50 - Laundry 2026-06-23 (to HitBTC)
- 0xe3f5aad8f11732e52fba995774fa7dca26b771d3 - Laundry 2026-06-23 (to HitBTC)
- 0x3880bd6f82c7fad49e8c82c68fb3ee1ae157432d - Laundry 2026-06-23 (to HitBTC)
- 0x9d51c150d55b21662128ed8a6bb68c753fe7106e - Laundry 2026-06-23 (to HitBTC)
- 0x96a3ba2cc3b9aa7e734e8a5b164393210fd987de - Laundry 2026-06-23 (to HitBTC)
- 0x312d6d638b814271f21dd5ea7f07ab39095d3701 - Laundry 2026-06-23 (to HitBTC)
- 0x164899fd53a7fd010cf95d59c62b6cae19da316d - Laundry 2026-06-23 (to HitBTC)
- 0x5bff75ab8e34f6ea8d79a8b79e967cd699820834 - Laundry 2026-06-23 (to HitBTC)
- 0xa3cc6d5788d1af3b8ee6988f652c5a86bffdc7ba - Laundry 2026-06-23 (to HitBTC)
- 0x0bb81a7eea859769c30e078a1601da67d86630bb - Laundry 2026-06-23 (to HitBTC)
- 0x73c5d37b736cff5e79a207035e1a4eb8c93a277f - Laundry 2026-06-23 (to HitBTC)
- 0x203beef0d4432f39920deabbe5326782988d9b89 - Laundry 2026-06-23 (to HitBTC)
- 0xa4d638f8acf58f405b35ff5ba3e76fe4c76f225e - Laundry 2026-06-23 (to HitBTC)
- 0x241bdf8d738cd4da16ef9bea874a88d2e7d1af7e - Laundry 2026-06-23 (to HitBTC)
- 0xa9932596e47091c31f08ee2d5e732eda315058bf - Laundry 2026-06-23 (to HitBTC)
- 0x8a309f99024e6e2e15cb5f739e174283c76f3a39 - Laundry 2026-06-23 (to HitBTC)
- 0xa0542ef53180a5edf46b79641d2e0d2eeed28f43 - Laundry 2026-06-23 (to HitBTC)
- 0x43516603be07ed3fe84b97bf610230d3d8252736 - Laundry 2026-06-23 (to HitBTC)
- 0x9d41cfdb92f99cd1a4a03992119525b89a2c78df - Laundry 2026-06-23 (to HitBTC)
- 0xeab10f232548d301647501b9c923d4979797dc14 - Laundry 2026-06-23 (to HitBTC)
- 0xa509ea26664b46e42620b006f33a8d347da08027 - Laundry 2026-06-23 (to HitBTC)
- 0x556d4a51dcf9eac626616f243e09b52947894dda - Laundry 2026-06-23 (to HitBTC)
- 0x4e147deec5c58a6c99a68f47a9de6d50b515fe42 - Laundry 2026-06-23 (to HitBTC)
- 0xd704fae8d97490cd141bf5819a1681fd63323090 - Laundry 2026-06-23 (to HitBTC)
- 0xc2566b13e07d7f0bddd5346b69aae8e04e21be75 - Laundry 2026-06-23 (to HitBTC)
- 0x8ca28d201648425a391039fdf594210b66fef87f - Laundry 2026-06-23 (to HitBTC)
- 0x6bdd6f47c0c91deeac2cd2981be6e449d9066cdb - Laundry 2026-06-23 (to HitBTC)
- 0x6a63bc0f914e1986235997a24ed72e777b73157b - Laundry 2026-06-23 (to HitBTC)
- 0xf90ee2d8421d4facb1d35e5772791b72d474b510 - Laundry 2026-06-23 (to HitBTC)
- 0x739f1a6d3121d6481e75e2c1b6e86d1c6f9e5518 - Laundry 2026-06-23 (to HitBTC)
- 0xa8b08079c51dcd62931fd846cd596823e5d1bbc7 - Laundry 2026-06-23 (to HitBTC)
- 0x6bb3fd1b647764034f5d8a907cb37c583817af77 - Laundry 2026-06-23 (to HitBTC)
- 0xac7693f0b773a747a0f42675bab5f8550985194e - Laundry 2026-06-23 (to HitBTC)
- 0xbc7265891b91d77781da732202b9a7db77371709 - Laundry 2026-06-23 (to HitBTC)
- 0x52df64ecd5fa16fce48afbbc726201cacb061423 - Laundry 2026-06-23 (to HitBTC)
- 0xbccc0a21c4aa971c60246d71233e49ab8d7c6a08 - Laundry 2026-06-23 (to HitBTC)
- 0x3d4198421fb84a97e8a9588d3804cef61ed67e85 - Laundry 2026-06-23 (to HitBTC)
- 0xceeab5648e7dee4794af317d3b231804213dd558 - Laundry 2026-06-23 (to HitBTC)
- 0x54da13c39b30ae3b2385df697186efc4994c7be5 - Laundry 2026-06-23 (to HitBTC)
- 0x55da5a05d34b8f69545007cf92e20c63d025378e - Laundry 2026-06-23 (to HitBTC)
- 0x52dadf76e26ee91cc3f6c6f3b137d0988bfdc0a3 - Laundry 2026-06-23 (to HitBTC)
- 0x8cafef24bb4e3c5553329780f6af17c4f309d9f5 - Laundry 2026-06-23 (to HitBTC)
- 0x26b679f7f104e18851bf0db309fc39918642d489 - Laundry 2026-06-23 (to HitBTC)
- 0x753b7e95214336ae3bafa6fac6e2e9e00893c305 - Laundry 2026-06-23 (to HitBTC)
- 0xdb1d6c128ee274cb9d3739728414f3ee1f9b5c84 - Laundry 2026-06-23 (to HitBTC)
- 0x449a9de831852f3e7e3b7fcd1420c48a32938ab5 - Laundry 2026-06-23 (to HitBTC)
- 29RcoNZ3VWR6Mc982UJ8mMrRE6gEoBvm23b5xtin1LM1 - Laundry 2026-06-23 (to HitBTC)
- HaqFC5Bm7Ncwjk4DDcibZYJPE3pFZ5micqescwvYujpQ - Laundry 2026-06-23 (to HitBTC)
- EcsoHAYeeCCivLaWhUCTmZny1RrbFPtGZh68tpYZW7pd - Laundry 2026-06-23 (to HitBTC)
- HVB2TKnYbfpxKk76XrqurLhPnL9JprCG5mDGKrMwsoc - Laundry 2026-06-23 (to HitBTC)
- 2XGAmj2jeDCWoPoP1XqHbvKhxvy5NCRjHkDYwZLCz7Ud - Laundry 2026-06-23 (to HitBTC)
- 8KJ93wHt45YUzfBRsaMX32uqxH3HSkDv14nKLEe6swzD - Laundry 2026-06-23 (to HitBTC)
- 4HbX2CyihqDcSkc61QWBcKvsypZM6nA1m6kxmrfNFEao - Laundry 2026-06-23 (to HitBTC)
- BQYG2GxfMXW8GH6k8Z6qnXid3HfmvnJb4MfJKbTB7NPP - Laundry 2026-06-23 (to HitBTC)
- 6oHcRQCvJdYxbdF4z3dyYZsrcs1uqsKXfeyH1LrVgDSC - Laundry 2026-06-23 (to HitBTC)
- 24bhT7FWkW9AA1W9CwbJ6fBeAkSwCdCGqpcAd6ZhLD78 - Laundry 2026-06-23 (to HitBTC)
- 7wK2ddcuUrhXakBTpLAkcZA4un47k4BRbXy9mg7dj6Mn - Laundry 2026-06-23 (to HitBTC)
- 9NSwYQXNdXWz6Jnpd6ihKoqw9onzutjaJ5GhLD9ucoQM - Laundry 2026-06-23 (to HitBTC)
- 8DRJVVuzf92qT1yYoouNKyupHpcHzei5nHn8KJxPpVWm - Laundry 2026-06-23 (to HitBTC)
- 2kKX7wRsvvJtxi5sCFivYvb8P8VAHv6W3yh3TTffgpCL - Laundry 2026-06-23 (to HitBTC)
- ECJUxKmujY3wF8DF8kctuzoQd6SjDqyY8Eo6VYqcfcM3 - Laundry 2026-06-23 (to HitBTC)
- J76NokUbfNXJrGVpm9azCgMkz2tb2Qxmw3Mqekp8CT49 - Laundry 2026-06-23 (to HitBTC)
- HsDMHJgdEiEr6wZVp9MYQrKq75jjAZSePKygdzMBUvkn - Laundry 2026-06-23 (to HitBTC)
- 8cx4GwTXPVkeGycBnW4i3vTf9D76XjTacspwoxytHoyx - Laundry 2026-06-23 (to HitBTC)
- 2hMoiumw6LGWdt9CGvoraUrp1bXA5ytnyKMf5YiDDwrt - Laundry 2026-06-23 (to HitBTC)


- 0xb4a7a9485d250b424d1a0ecef71f4f095c674212 - Laundry 2026-06-26
- 0xccd5431ea669568464bad1e0646bff974020f003 - Laundry 2026-06-26
- 0xca52d3d128f56296c14c64010f988f8d6449874d - Laundry 2026-06-26
- 0x952fbc5e4499d38063bf38955781a8d152d95251 - Laundry 2026-06-26
- 0x6f803f05b568d560b8f8521b37efb676b6bd927b - Laundry 2026-06-26
- 0x82eb12a4a3646ef94052655d6471353cbd4a693b - Laundry 2026-06-26
- 0x9c90559845e66bceba09d986ffad2a8b1d7b0808 - Laundry 2026-06-26
- 0xee3d0714607098f58677dd1e1029a5904ef8bdbd - Laundry 2026-06-26
- 0x9b5feb870ef6839905af99c1fc0eae22a57f3e76 - Laundry 2026-06-26
- 0x3a3e5a15f70c6a896cb0b0ab7f9f45c5def03e97 - Laundry 2026-06-26
- 0xb36114ecfde1aa80b452fb3e5b89d9ca91807fea - Laundry 2026-06-26
- 0xbc225a251c7db1ae88b31fa00d362bf84d49eaf3 - Laundry 2026-06-26

- 0x4e424e28eee49510f13450a7b793b6193f30b9bb - Pre-dex
- 0x1d800abb80424f56c08473476d522053340ed47e - Pre-dex
- 0x9cc6d4bc79aa16434fde0f30f9f3bfe2e4cd0899 - Pre-dex
- 0xdf0027587e5882f438961c2794ebfaefc3611a38 - Pre-dex
- 0xdb3ce4b5cf1ef1719a0af513bb654fb8c6ab8499 - Pre-dex
- 0xd42f59363649f3debf25ec6e5b418458d1f3c3cc - Pre-dex
- 0xc3601b3aa59acc11315dd6a64174a56ce0a59eee - Pre-dex
- 0x438928d15fe0ba5208bbabf142121c83fef8fa31 - Pre-dex
- 0x9a0a5258926b0755911379428ed2bfce4a89b820 - Pre-dex
- 0xcf9d6028169d7c6935136a21591410c6bd758520 - Pre-dex
- 0xec11e08d501c8f923c0bcef06a8ff58be102dfdc - Pre-dex
- 0x33cc4e6a8642e2f84f96193cffdc7e815ddde01a - Pre-dex
- 0x449b3bfc81fc2bfca2969e72988a04570e0e291b - Pre-dex
- 0x322d8af0000c9d71a6f37f1325586d5f353313cb - Pre-dex
- 0x5df2774cbd547fc4f2bf8600829d31ac8b54f6bf - Pre-dex
- 0x0d59c4a109921b8dd426e931f87a0544afcd243a - Pre-dex

- 0x3202f94da39660cd74ed49ffb0f6f161e61b6094 - Post-dex
- 0xae9b81503677fe194764a191f64584c71e902dd8 - Post-dex
- 0xac647b910c3547121b6aabcfb3e8f587cb365de9 - Post-dex
- 0x03e3daf1fd41e87b148580c86a78086e2a1d623c - Post-dex
- 0x273f5fcb3cb834425e01ed50f9d984d4c7991b0b - Post-dex
- 0xab1655d111382077e7aff52657022edba31c0b83 - Post-dex
- 0x2f061a1ef32aca6344d4bf22601ba43030a65636 - Post-dex
- 0xc53720c7d993454e04965090b1a30a215a337e9e - Post-dex
- 0x5868e9356dc2390d1d799bc6694c7a1731722c02 - Post-dex
- 0xdf117a95ff7532e5abade9424346cf8d2122c22e - Post-dex
- 0x81d5b7e63c738ce244260970600bcb4299e9edc1 - Post-dex
- 0xda5a1e6884d66b2b3281d58906bc6a7c42bfa23e - Post-dex
- 0xe0b776f20caac82ae0d6aac8862529db55c365ae - Post-dex
- 0x3800e4dc90685d6a4924ac8ace5469fc2986cac6 - Post-dex
- 0x5ca74b66b5c8fb409eec15cd2e179e01df93af09 - Post-dex
- 0x9d885e65e551d8f49364adb793471ad438f11996 - Post-dex
- 0xe4b18041de976c11e4a3be86b0accf43408cbafb - Post-dex

---


# Background

Strongly NOT TraderTraitor. Unknown group that popped up recently. Not one of the normal clusters.


## 2025-10-21
- `customizetions[.]com`
- `endesway[.]life`
- `Stable1 Investment Proposal (Draft) (EN).pptx.scpt`
- `M Management _Strategic OTC Collaboration Proposal.docx.scpt`
- `#1.Apeiron_Token_Transfer_Proposal.docx.scpt`
- `AM Management _Strategic OTC Collaboration Proposal.docx.scpt`
- `customizetions.com/click/down.php?u=0&tm=09sipd03&ver=`
- `endesway.life/compatibility/down.php?u=0&tm=10hsdcasib5&aver="_ & verString & "&type=" & cpu_type & "&langC=" & langCode`
- `endesway.life/compatibility/down.php?u=2&tm=10amotcp15&n=" nmB64`
- `endesway.life/node/handler.php?u=${uid}`
- `b489039b502afd8b8267853c4d2cf65f75b76aa1f128f13d332f7d26ffcbd114`
- `6149bacfb02eb3db6f95947bc57d89bfb92b90f16f92a61266ea6fbec81d10b7`
- `cc5f26770b5faf133bcdf26e0ebb9159f2f0770af6c0ebd63f56a480ea2fd364`
- `60a2222b76a227b40bb3942d02e96d175555fe5a613cb82745a557b9e598ba35`
- `3079d5cb077d53cd5101fd29d97f46a6a2c9458fa0c91fdeb03ba5095615b397`
- `17c73ec3298ead908cfe1f1c6193a4a957202ddaadac03b01859c27bd8cd5b7c`
- `04ef5ec4d7be0e5cfdec101c0e69cd1d186222ad6ec69f0d373c0655868efda2`
- `39e6cd8c7b2b414e3bfb35494619a339aa0d7c6ce1642195fa29b53f7d6dc148`
- `436dd0884c4095d96bdcff8ad9a37fbcb3e924fef8cb54f3885f300323d7a782`
- `d59e365cb046795966be2510eac04eec9f26f0e1c430383e4d319b1cee7ab14d`
- `e8b35333707a68770519772bdb9d739184da298004d3a1ce4980912bd875afaa`
- https://x.com/L0Psec/status/1987181570265112719
- https://x.com/moonlock_lab/status/1980683916571996312
- https://x.com/moonlock_lab/status/1980684233690746897
- https://x.com/500mk500/status/1980691618404724793
![](../images/2025-11-08_customizetions.jpg)
![](../images/2025-10-21_endesway_01.jpg)
![](../images/2025-10-21_endesway_02.jpg)
![](../images/2025-10-21_endesway_03.jpg)
![](../images/2025-10-21_endesway_04.jpg)
![](../images/2025-10-21_endesway_05.jpg)
![](../images/2025-10-21_endesway_06.jpg)
![](../images/2025-10-21_endesway_07.jpg)
![](../images/2025-10-21_endesway_08.jpg)
![](../images/2025-10-21_endesway_09.jpg)


## 2025-12-22
- `techcross-es[.]com`
- `Investor Profile (Japan-based) Shiro Arai.pdf.scpt`
- `techcross-es.com/include/plugin/kcaptcha/util/resource/controller.php?req=ask&tm=1211profile`
- `techcross—es.com/include/plugin/kcaptcha/util/resource/controller.php?req=contact&ac=" & v1_b64 & "&qd=" & V2_b64`
- `60dfa5b92193cdc80fd759cd5a228527b1019c4706e5a1ed2e9bce3c232ef531`
- `1fb86346bc1826db3349ddbb1f99536a4aef8c2cca67f7071942c61be88163ea`
- `898dd0fd4799ec6d95c09686f1b14b937cbd6608ae9e1642bb72a556a40591e8`
- https://x.com/malwrhunterteam/status/2003160026475859997
- https://x.com/L0Psec/status/2003207307933680062
![](../images/2025-12-22_techcross-es_01.jpg)
![](../images/2025-12-22_techcross-es_02.jpg)
![](../images/2025-12-22_techcross-es_03.jpg)
![](../images/2025-12-22_techcross-es_04.jpg)
![](../images/2025-12-22_techcross-es_05.jpg)
![](../images/2025-12-22_techcross-es_06.jpg)
![](../images/2025-12-22_techcross-es_07.jpg)




## 2026-01-20
- `sevrrhst[.]com`
- `sevrrhst.com/css/controller.php`
- `sevrrhst.com/inc/register.php`
- `FY2025 external audit`
- `[NAME]_TokenVesting_Confirmation`
- `Confirmation_Token_Vesting.docx.scpt`
- `3e4d35903c51db3da8d4bd77491b5c181b7361aaf152609d03a1e2bb86faee43`
- `f9e0376114c57d659025ceb46f1ef48aa80b8af5909b2de0cf80e88040fef345`
- `0f1e457488fe799dee7ace7e1bc2df4c1793245f334a4298035652ebeb249414`
- https://x.com/evilcos/status/2017885485826478274
- https://mp.weixin.qq.com/s/_qV7DRKO6L7uqHe7cgDQTQ?poc_token=HJ4hgGmjKd5hBfD0gKHp7eks-Xy6TGQDhWEJa_k0
![](../images/2026-01-20_sevrrhst_01.jpg)
![](../images/2026-01-20_sevrrhst_02.jpg)
![](../images/2026-01-20_sevrrhst_03.jpg)
![](../images/2026-01-20_sevrrhst_04.jpg)
![](../images/2026-01-20_sevrrhst_05.jpg)
![](../images/2026-01-20_sevrrhst_06.jpg)
![](../images/2026-01-20_sevrrhst_07.jpg)





## 2026-01-23
- `stomcs[.]com`
- `stomcs.com/css/controller.php?req=ask&tm=012202&ver="_& verString & "&type="_& cpu_type & "&langC=" & langCode`
- `EDD_Questionnaire_Individual_Blank_Form.docx.scpt`
- `952d0a1bf4a8e474ad043258e238d47753a5bb8ca138ed79d11e4cbd555d5fec`
- `1f351adb9a2fe44c42cc2a4588d22733ac58d0886f131d60567b7cdde800df3c`
- `97da02c63c120d1226de1e9a556878c3a3992990d8a6a587c93118788ee77ef2`
- https://x.com/L0Psec/status/2014695975789691342
- https://x.com/malwrhunterteam/status/2014611676042039493
- https://bazaar.abuse.ch/sample/952d0a1bf4a8e474ad043258e238d47753a5bb8ca138ed79d11e4cbd555d5fec/
![](../images/2026-01-23_stomcs_01.jpeg)
![](../images/2026-01-23_stomcs_02.jpeg)
![](../images/2026-01-23_stomcs_03.jpeg)



## 2026-02-06
- `prvservice[.]com`
- `prvservice.com/css/controller.php?req=...`
- `Pantera_Token_Investment_Summary.xlsx.scpt`
- `644ab679c58daa1ac11c63d8604a6c85fe3151499623d43fb327611f07b5e5fe`
- `1556fab75d2d2908b1852956f3c9f29c52acce615fb8e80f117e5f0adfd296bc`
- https://x.com/L0Psec/status/2019773636647768330/
- https://x.com/L0Psec/status/2019773640510677128/
- https://x.com/L0Psec/status/2019773642133885015/
![](../images/2026-02-06_prvservice_01.jpeg)
![](../images/2026-02-06_prvservice_02.jpeg)
![](../images/2026-02-06_prvservice_03.jpeg)


## 2026-03-18
- `ecoferros[.]com`
- `ecoferros.com/wp-content/plugins/elementor/core/page-assets/captcha/controller.php?req=trouble&tpl1=0316dcgaudit&ver="&verString&"&type="&cputype`
- `Digital Currency Group (DCG) - Audit Confirmation Request.docx.scpt`
- `CMCC Global - Audit Confirmation Request.docx.scpt`
- `Audit_Confirmation_Request_–_CMS_Holdings_LLC_MHA_CAYMAN_FID161798`
- `CMS Holdings LLC - Audit Confirmation Request.docx`
- `CMS Holdings LLC - Authorisation Letter 2025 - Signed.pdf`
- `61b56c8c2df374861c8b23e6c555456f34e17e5638ea9965f721c3ffe77f57ca`
- `9526d8b337a176a76d960867b281bba06310e3ef58056904591c510e51d90839`
- https://x.com/L0Psec/status/2034379795635548484
- https://x.com/txhaflaire/status/2034585166086111267
![](../images/2026-03-18_ecoferros_01.jpeg)



## 2026-03-19

- `preyed[.]de`
- spartangroup[.]capital
- `46.62.140.211:80`
- `https://go.skimresources.com/?id=3D71026X1587439&isjs=3D1&jv=3D15.4.2-stac=kpath&url=3Dhttps%3A%2F%2Fclassyegytours.com%2Fwp-includes%2Fjs%2Fcommon%2F=inc%2F%3FTpZkZwoUneKdoGwEa=3DkBGEDlcN1a8dPdp5hf7VgBO1aV7EVwjgsNxVt07w1fJXy5=D_SpTcFeKcPSPNVwwEp2W9sGI5g1qktmnFrcJeAbvScR-b10bts5U-QrDycg`
- Subject: Fwd: [Action Required] IMPERSONATED_VC - TARGET_COMPANY - Token Allocation & Distribution Summary Request
- Token_Allocation_Distribution_Summary.xlsx
- IMPERSONATED_VC - Token Allocation & Distribution 
- Summary - FY2025 Audit
> "We would appreciate it if you could take a brief moment to review the shared *Token_Allocation_Distribution_Summary.xlsx*, coordinate internally as appropriate for completion, and return it to us by email no later than *March 24, 2026*."



## 2026-03-24

- `poydrass[.]com`
- `dragonflycapital[.]xyz`
- `Dragonfly_Investment_Confirmation.zip`
- `Request_Letter_Dragonfly.pdf`
- `Investment_Confirmation_Statement.docx.scpt`
- `https://poydrass.com/[path].php?r=[val]&eq=contact&msg=[base64_data]&mt=[val]`



## 2026-05-14

- `berkowerllc[.]org`
- `Paradigm Operations LP - Audit Confirmation Request Form 2025.docx.scpt`


