# LayerZero / KelpDAO / rsETH

Date:: 2026-04-18

Amount Stolen:: $293,720,000 (116,500 rsETH)

Tags:: 👛


----


# Details

### LayerZero Incident Report

- 2026-03-06 12:59 UTC: A LayerZero Labs developer on the RPC team was socially engineered into cloning a malicious GitHub repo. It dropped FLATROOF and ROOFDECK on their Mac. EDR missed it.

- 2026-03-30 – 2026-04-16: The attacker used the developer's stolen session keys to get into GCP and GitHub, through ExpressVPN, NordVPN, and Mullvad.

- 2026-04-16 – 2026-04-18: They moved through GKE and patched the running `op-geth` process in memory on two clusters. The poisoned nodes lied to the DVN and gave correct answers to LayerZero's own monitoring.

- 2026-04-18 16:30 UTC: They DoS'd the external RPC providers, which forced failover to the poisoned internal nodes.

- 2026-04-18 17:35 UTC: 116,500 rsETH unlocked. It worked because the rsETH channel was set to a 1-of-1 DVN. DVN signing keys were not compromised.

- CrowdStrike and Mandiant attribute it to DPRK with high confidence, and to UNC4899 / TraderTraitor with medium confidence.

- Indicators:
  - `github[.]com/pi2infra-can-4/gtn-candidate-repo.git`
  - `registry.hashicorp-aws[.]com` + `diagnose.hashicorp-aws[.]com` (fake Terraform registry)
  - `io.caiai[.]net` + `technicais.sytes[.]net` (FLATROOF C2, also uses Telegram)
  - `commsouthindia[.]com` (ROOFDECK C2, also uses Nostr relays)
  - `f1df3737c972c5caf070d21a86f132648e6fe1ca07ba541c73eb30f1e4e96390` (terraform-provider-awsbeta_v1.0.0)
  - `6328567511d88fdc2ae0939c5ef17b7a63d2a833881900de018a4f12f4982525` (FLATROOF, SystemUpdate)
  - `61a110681a70af3dc21634558e12b1c00964f0cf48e90c89896eb0fda1e60b2d` (ROOFDECK, iSync)
  - `ce8a08a888457dd6f44041acbef5db011edf5c6cda29fe603f653087d62f4a5f` (op-geth launcher, carved from memory)
  - `5a90ae020ae40965848b7a344cd6e1439b63ab6c56489d4a16c2cfb97ecb034b` (op-geth monitor, librpcmon.so, carved from memory)

- [Source: LayerZero](https://layerzero.network/publications/kelpdao-incident-report.pdf), 2026-05-18


### After the Hack

- By 2026-06-01 the attacker had laundered nearly all of the ~$220M that wasn't frozen, going through Wasabi and then Tornado Cash.

- [Source: Cointelegraph](https://cointelegraph.com/news/kelp-dao-recovery-hacker-launders-most-funds-293m-exploit), 2026-06-01

- The 30,766 ETH frozen on Arbitrum got tied up in court. On 2026-05-01 people holding unpaid judgments against North Korea got an SDNY order blocking the DAO from moving it. On 2026-05-08 the judge allowed a transfer to an Aave-controlled wallet, with ownership still to be decided. *I found no report of a final ruling.*

- [Source: BeInCrypto](https://finance.yahoo.com/markets/crypto/articles/arbitrum-kelpdao-freeze-backfires-us-160122096.html), 2026-05-02 + [Source: Yahoo Finance](https://finance.yahoo.com/markets/crypto/articles/arbitrum-dao-granted-liability-reprieve-210148365.html), 2026-05-11

- On 2026-06-27 funds from this theft commingled with funds from the [Humanity](./humanity.md) theft.

- [Source: ZachXBT](https://t.me/investigations/347), 2026-06-27


# Further Reading

- https://gist.github.com/banteg/705d0284513b74ad20f61d90f5b5de62
- https://governance.aave.com/t/rseth-incident-report-april-20-2026/24580
- https://layerzero.network/blog/kelpdao-incident-statement
- https://layerzero.network/blog/layerzero-labs-kelpdao-incident-report
- https://layerzero.network/publications/kelpdao-incident-report.pdf
- https://radar.securityalliance.org/initial-takeaways-layerzero-dvn-incident/
- https://t.me/investigations/314
- https://t.me/investigations/316
- https://t.me/investigations/347
- https://x.com/banteg/status/2045614712381923530
- https://x.com/ImperiumPaper/status/2045883103105737006
- https://x.com/josefabregab/status/2045645837527564445
- https://x.com/KelpDAO/status/2046332070277091807
- https://x.com/KelpDAO/status/2051754226351771772
- https://x.com/LayerZero_Core/status/2046081551574983137
- https://x.com/LayerZero_Core/status/2052876712653013173
- https://x.com/lilbagscientist/status/2045621121098174798
- https://x.com/OAK_Res/status/2046637948205170813
- https://x.com/stonecoldpat0/status/2045626587123679427
- https://x.com/tayvano_/status/2046691431390327151


### Rugging DPRK

- https://arbiscan.io/tx/0x5618044241dade84af6c41b7d84496dc9823700f98b79751e257608dac570f6b
- https://x.com/arbitrum/status/2046435443680346189
- https://x.com/tayvano_/status/2046442550761000996
- https://x.com/sgoldfed/status/2046466504594530319
- https://x.com/chrisbima/status/2046473922573733981
- https://x.com/_weidai/status/2046456001927532784
- https://x.com/momir_amidzic/status/2046479040958312589
- https://x.com/hosseeb/status/2046450856707699084
- https://x.com/griffgreen/status/2046446942494802274
- https://x.com/stonecoldpat0/status/2046446826174529660




## Onchain

- 0x4966260619701a80637cdbdac6a6ce0131f8575e - Theft Initial Caller?? (2026-04-18)
- 0x8B1b6c9A6DB1304000412dd21Ae6A70a82d60D3b - Theft Initial          (2026-04-18)
- 0x1F4C1c2e610f089D6914c4448E6F21Cb0db3adeF - Theft Int.             (2026-04-18)
- 0xeBA786C9517a4823A5cFD9c72e4E80BF8168129B - Theft Int.             (2026-04-18)
- 0xCBb24A6B4DAfaAA1a759A2F413eA0eB6AE1455CC - Theft Int.             (2026-04-18)
- 0xBb6A6006Eb71205e977eCeb19FCaD1C8d631C787 - Theft Int.             (2026-04-18)
- 0x8d11AeAC74267DD5C56D371bf4AE1AFA174C2d49 - Theft Int.             (2026-04-18)
- 0x1B748B680373a1dd70A2319261328cAb2a6F644c - Theft Int.             (2026-04-18)
- 0xE9E2F48Bb0018276391AEc240AbB46e8C3caD181 - Theft Int.             (2026-04-18)

- 0x5d3919f12bcc35c26eee5f8226a9bee90c257ccc - Theft Holding          (2026-04-18)

- 0xf9802c5eb6b972ba686afa7ca615910ea8310b85 - Tranche 1               
- 0xabc82c8975c922e5aa836b4afd36fad4511a65b8 - Tranche 2               
- 0xd4b87bab0ee142182f7f6da030aefe3e7f171530 - Tranche 2.1
- 0x62c72510016732333e68177d388a8111643fc64e - Tranche 2.2

- 0x6cd95e71c0e5fad6506b7c588a5af0251aee1e3a - from Tranche 1
- 0xc91f8d6200fc427d5993f58b428882ffad8fa7d9 - from Tranche 1
- 0x204a5492f60b771e8622a813bfe1ee3e90a53d6d - from Tranche 1
- 0x261a1fdf0e4142eec9c4d332eb3073b1dfcddd8a - from Tranche 1
- 0xfe9464ac9e0df5c9d494a91ddf8d4347168af708 - from Tranche 1
- 0x5d9f44df6557d9b0bcbf1bdc1184b3c1bf4f409b - from Tranche 1
- 0x798ee741b343fb923fd3f57d6fe36bebea891bd9 - from Tranche 1
- 0xc93f214fcb06c0056e880c05f9ad26761d7f744d - from Tranche 1
- 0xa42430be7176f1e04becaa290592035f1b095c40 - from Tranche 1
- 0xa3b8b3b154a25be0ec76958b3439f79483f06dba - from Tranche 1
- 0x008036baf1caa1037fbdbbf89ab10aa86f6af23f - from Tranche 1
- 0x4113817e3575a82611aad1f00c3f42fce0180851 - from Tranche 1
- 0x9f8e03bf8317d10d0ed65a0e18cde5ecd82bcb2a - from Tranche 1
- 0xd592f25c3d884292199036b960ab1d811d539581 - from Tranche 1
- 0xabfa2817278527a6fc39db0eea337326650fa995 - from Tranche 1
- 0x7003b7175a6d2bfa7cfe979a4b52c41daef98ab7 - from Tranche 1
- 0x135ce9826b006c83dd9c85249cb7adbdd1d8efaa - from Tranche 1
- 0xf8f202776eb1a671933cd0ebf09d68c17d26d546 - from Tranche 1
- 0xa6f97bad824f2f97a8ae4a05f8d5a7c4725fdc3b - from Tranche 1
- 0x880a1d8143f552c05642190f12cdd476019a0332 - from Tranche 1
- 0x6a3e2e229b473b1181a897e4d72650da2d381b18 - from Tranche 1
- 0x60167acde3b5f56bd0b42a700b027048039f886c - from Tranche 1
- 0x29e725158db6dbcac1b1ae712480f66f90787e9a - from Tranche 1
- 0x3201d5bc011a8009b1426be86da79f013e2cba31 - from Tranche 1
- 0x615c0103c9c8f6beb4a5224d85f6ef935da32097 - from Tranche 1
- 0x664fb625351025e63fd2d6a6ff6341ecab09ff06 - from Tranche 1
- 0x64cabeeee8a2e7b01a29b31dcf4548a8a28115d8 - from Tranche 1
- 0x266b12aa633092b664073ecee1b1269af370b273 - from Tranche 1
- 0xc0acf62fdcb47a8e87f760197acb9d90df87cd3f - from Tranche 1
- 0x79d486b6607dd143fb2aee2a71c5c15d4c21e4ec - from Tranche 1
- 0x170c28afc8b052ce66b85165af97c8fa17cadc86 - from Tranche 1
- 0x2a016e7b0e53bece1e4a76282f3cfb5ec876a796 - from Tranche 1
- 0xaf35c2f88637326d9de33d69b91d090090456c10 - from Tranche 1
- 0xa8e1f5b797af74956b0f9bb71ec1d93dd9ebe3aa - from Tranche 1
- 0x7fe807a57e6c875c897a2cb841233425e250b991 - from Tranche 1
- 0x1c1a82627da9a8a09c8df8078b2a57008be19097 - from Tranche 1
- 0xf9092320f85d3be63a87d77ab5d1807848756236 - from Tranche 1
- 0xc00f04a33ca521ca167903b5ae59810013ecb7af - from Tranche 1
- 0xbb10dba6fc24fe2f2b0ed05c548a4271d1274046 - from Tranche 1
- 0xa0a700e4dcc2519d589c4716b255d9d20c6ecfb9 - from Tranche 1
- 0x42a71a7ed12582378d4a4567a1af6bad4f03df84 - from Tranche 1
- 0xd57ab8e692dc6dfe19d98dd9b9c331f26742265b - from Tranche 1
- 0xb4a6e69f7dc3866914b568f3de4f3d8b47d80ca5 - from Tranche 1
- 0x18102f56e7af4228344ca81d67714e14835e87c0 - from Tranche 1
- 0xfb882eda2863af7c5d6110e07dc6a5571d2f4db6 - from Tranche 1
- 0x10fc5cf1b74e80b1f14b993e2b6fd11cef52eabe - from Tranche 1
- 0xbdb43170a3e96827700d15fe09a4cab60fce5886 - from Tranche 1
- 0xc45be661388e339717dd1e1a7e8401e294b1f00d - from Tranche 1
- 0x8a9807b1f403b1b5df167cc653124bb6e378bcdc - from Tranche 1
- 0x5677ce452e1447d3fce3ecbabdf5314937482076 - from Tranche 1
- 0x29958fa659870bc04de9d4a4c8f5242fc84e33be - from Tranche 1
- 0x6a1b62682e15809ecef5223b2d49822b667c63fe - from Tranche 1
- 0x496b287043e9a7146d9f39014c0d6ebfb21dfabe - from Tranche 1
- 0xbc14cf2d2558a3fa6983eb10d267da4083489029 - from Tranche 1
- 0xb5f874eae8dbf82e2306dea4338574bf8d04e15c - from Tranche 1
- 0x0b190462d237eeb568f28bc969517b3d5da3b8e4 - from Tranche 1
- 0xa35dac930501aa34e2f110c12c19df6f1446053b - from Tranche 1
- 0x532037c76362539281b352042e5c0d943268a017 - from Tranche 1
- 0xf4d269b0dc84a41e6cfd7efeeda1b9bb372f7f1d - from Tranche 1
- 0x4a8fb59994e76cb38b2b9fa99572255af9479c35 - from Tranche 1


- 0x86e4daf3a48a7c9363c9e8db131e3cf6a2afc695 - from Tranche 2.1
- 0x53683c9c32bac9e3cfa065eea3499f8a42dba4ff - from Tranche 2.1
- 0x14fa51bb5d6ac147d902f738bf103f36d75b80ab - from Tranche 2.1
- 0x813ec3d3b60a74e126913919eb03859595838bf4 - from Tranche 2.1
- 0xc2dc2b80f605b058066889ec522d08ad388aa882 - from Tranche 2.1
- 0xba65a13e65b8c0e5498555066d86f3205aceae47 - from Tranche 2.1
- 0xb0f4f748995a42674233d1f4c968215329211890 - from Tranche 2.1
- 0xfe7e8d3a2d883c4739df70df29379efacf08b294 - from Tranche 2.1
- 0x8d35d5d0e6d0619224d90d526aae773ca3a01ca8 - from Tranche 2.1
- 0x33f6c752e69d04f2ab162d9cc2ff8d1766326f18 - from Tranche 2.1
- 0x5217d768dca88556f55169ab211ab5798c4aaf82 - from Tranche 2.1
- 0x87aaff5e0a42f614366b8a21fe4686d899168e50 - from Tranche 2.1
- 0x931d0378cd2b5263f7bb5e0ac746f1513acb7293 - from Tranche 2.1
- 0xb33bf2d649203b3bb5f09bab866d4cf8a85bdd5c - from Tranche 2.1
- 0x64013af448a132ee40fd2490536c81904c753a84 - from Tranche 2.1
- 0xde8b33d8a603ff772f174fe399c6d713fcc437c6 - from Tranche 2.1
- 0x70f66e60baf0c658529b2d202d930d5f9ace81a0 - from Tranche 2.1
- 0x6cd95e71c0e5fad6506b7c588a5af0251aee1e3a - from Tranche 2.1
- 0xc91f8d6200fc427d5993f58b428882ffad8fa7d9 - from Tranche 2.1
- 0x204a5492f60b771e8622a813bfe1ee3e90a53d6d - from Tranche 2.1
- 0x7fe807a57e6c875c897a2cb841233425e250b991 - from Tranche 2.1
- 0x1c1a82627da9a8a09c8df8078b2a57008be19097 - from Tranche 2.1
- 0xc00f04a33ca521ca167903b5ae59810013ecb7af - from Tranche 2.1
- 0x42a71a7ed12582378d4a4567a1af6bad4f03df84 - from Tranche 2.1
- 0xd57ab8e692dc6dfe19d98dd9b9c331f26742265b - from Tranche 2.1
- 0x18102f56e7af4228344ca81d67714e14835e87c0 - from Tranche 2.1
- 0x532037c76362539281b352042e5c0d943268a017 - from Tranche 2.1
- 0xb415e0799ec382dc41da0b50ed8ac7d29e704567 - from Tranche 2.1
- 0x5faff66de2189fdb3988391d58235b1a869892e2 - from Tranche 2.1
- 0xb78e7ca2f83a12a8537685add298ff6aa4200ed7 - from Tranche 2.1
- 0xcd270161df8a428c5e6a0cbda4319109846c671e - from Tranche 2.1
- 0x3e4ed9ee5130c49d1e9ea32b9d9947054fbb21f1 - from Tranche 2.1
- 0x5861f38aa189d39f98bb0776495629c0e1352038 - from Tranche 2.1
- 0x0eaaec4e8299409faaa93e81ef5ed49d1ca90b69 - from Tranche 2.1
- 0x118a2d8ab50679450aaa738815b228a52c8bc8bf - from Tranche 2.1
- 0x9da972bd82fc8885e5c311090e5919e333e91057 - from Tranche 2.1
- 0xa84a65f26eb4e856ff0bd9cecf8a225921ec419b - from Tranche 2.1
- 0x5d3dc06f34af49321d91c53b7e8ab697ba9858ee - from Tranche 2.1
- 0x4f898f7d51f040e35192a9fb7048c385b77b386e - from Tranche 2.1
- 0x4d1cc0b6bc2d5c4c0927e157a8a227843e57bb79 - from Tranche 2.1
- 0x466bb3299659da4924fa07f170f6005d731ceba3 - from Tranche 2.1
- 0x6dfb18f205903ba68abd13f4c2d7e2ca1252ece6 - from Tranche 2.1
- 0x52942438d56109dd9ba2ca96d837a41e286c6d0a - from Tranche 2.1
- 0xb821307f0e9d98ee5b2312104f7303fa794df532 - from Tranche 2.1
- 0x5531d947679fd726a374e4542b5f03f907ecb59d - from Tranche 2.1
- 0x63ef4adc5a048147f97928152fcb9a4ece3f7779 - from Tranche 2.1

- 0x6cd95e71c0e5fad6506b7c588a5af0251aee1e3a - from Tranche 2.2
- 0xc91f8d6200fc427d5993f58b428882ffad8fa7d9 - from Tranche 2.2
- 0x204a5492f60b771e8622a813bfe1ee3e90a53d6d - from Tranche 2.2
- 0x1c1a82627da9a8a09c8df8078b2a57008be19097 - from Tranche 2.2
- 0xc00f04a33ca521ca167903b5ae59810013ecb7af - from Tranche 2.2
- 0x42a71a7ed12582378d4a4567a1af6bad4f03df84 - from Tranche 2.2
- 0xd57ab8e692dc6dfe19d98dd9b9c331f26742265b - from Tranche 2.2
- 0xb4a6e69f7dc3866914b568f3de4f3d8b47d80ca5 - from Tranche 2.2
- 0x18102f56e7af4228344ca81d67714e14835e87c0 - from Tranche 2.2
- 0xc45be661388e339717dd1e1a7e8401e294b1f00d - from Tranche 2.2
- 0x14fa51bb5d6ac147d902f738bf103f36d75b80ab - from Tranche 2.2
- 0xfe7e8d3a2d883c4739df70df29379efacf08b294 - from Tranche 2.2
- 0x8d35d5d0e6d0619224d90d526aae773ca3a01ca8 - from Tranche 2.2
- 0x33f6c752e69d04f2ab162d9cc2ff8d1766326f18 - from Tranche 2.2
- 0x5217d768dca88556f55169ab211ab5798c4aaf82 - from Tranche 2.2
- 0x87aaff5e0a42f614366b8a21fe4686d899168e50 - from Tranche 2.2
- 0x3e4ed9ee5130c49d1e9ea32b9d9947054fbb21f1 - from Tranche 2.2
- 0x0eaaec4e8299409faaa93e81ef5ed49d1ca90b69 - from Tranche 2.2
- 0x9646356db09568ab6e5255eab85db0cf806aeb76 - from Tranche 2.2
- 0xeb668c367fe863cc52be8842451a95ba4a8189ba - from Tranche 2.2
- 0xa8c5d96e6f8e59428c22d14c28f9e2886eae585c - from Tranche 2.2
- 0xac120e4b673ca9d78c6742ee9dda56a28b8528d2 - from Tranche 2.2
- 0x47fe3c282567ead9d59a8569f335b06840186376 - from Tranche 2.2
- 0x7a4a81b5361d8c966552481d695c92074e1139f0 - from Tranche 2.2
- 0xb6aca4177136ac156ada3fd2edaa86ee805a63cc - from Tranche 2.2
- 0xb2fa52beb766d80344f644ddf65586fea63a7716 - from Tranche 2.2
- 0xfe91738ac28ccfe5d8271aba6bf43221201b1f0d - from Tranche 2.2
- 0xe0dc6fa76ec8ab30d425e5ec764b24315b54b1b4 - from Tranche 2.2
- 0x9c2eba6072b8acf6f1410869691668384473403b - from Tranche 2.2
- 0x6520168313ab0413b710506827b69b6db5202234 - from Tranche 2.2
- 0x42e06eec27f5c751f0a1fd86558f3bd4c55e79d9 - from Tranche 2.2
- 0x863edf473d20feb64f444f4a68783ae5ac6154f7 - from Tranche 2.2
- 0xb1bc5888f08c6ee92738aa4ced2c38d43c8ca9da - from Tranche 2.2
- 0x162e3d4902c0209b2e7a7788ff9318133f909ecc - from Tranche 2.2
- 0x49e2f99bced977032eef5184d281bac6ef1970d2 - from Tranche 2.2
- 0xa8f9efaaa14f28ed4017b25c2c58f8d0847dd327 - from Tranche 2.2
- 0xd8075b232413320126861af828a10845bde3eaff - from Tranche 2.2
- 0x420c3d07aec833f63f3e8206e5847f3a57fe3bc0 - from Tranche 2.2
- 0x8f7902f1450ddbd905b1247e85ce4a40c60a86e4 - from Tranche 2.2
- 0x8a5868dbd1f3a73577fe55eebcf0f9e2b269aff3 - from Tranche 2.2
- 0xac425996c35e06a0768cb420a06be65ec7bf5fe0 - from Tranche 2.2
- 0xee01aceaa9e1098fc647085a7084ea6ed35f606c - from Tranche 2.2
- 0x805c321ef17d224dda42aabce91bdac8832e6032 - from Tranche 2.2
- 0x18fb19e303f672c1bad9a0d0a05b68e690311b39 - from Tranche 2.2
- 0x6099b483fe33a5b7a2ed6a858afeb22e10d292fd - from Tranche 2.2
- 0x67df5cb5a5501c0ca0d47694e1abf3a7e4b24a89 - from Tranche 2.2
- 0xb79c34f48723e18ead2b57c9cd3091ebef4cd207 - from Tranche 2.2
- 0xe58df8599e46ff58d5d2f0abc529b78948218fc6 - from Tranche 2.2
- 0x4e765ffdf287f37d72087ff741f193d2dde57d35 - from Tranche 2.2
- 0x32dd0a6ca97f04033b8f4f09609e6590f6036da3 - from Tranche 2.2
- 0xe474f2c656738a9782f03761e86772dc6fa6ed4c - from Tranche 2.2
- 0x08b863b7648137b98ebb0d8f0152753e19f4161c - from Tranche 2.2

- 0xF585F57c93e4FB8ea97D9E8E6310354Bbc4DEfb9 - Commingles
- bc1qt3fxzwgqayqgukgr6ny5ns9vpdpcgt72f6wwfs - Commingles

- https://x.com/SpecterAnalyst/status/2046669850311852336



## Demix Source

- bc1qdm698ys6eur6lr7n3a3sp6lanu22nz2r9z4hr5
- bc1q7mqalewz3ntymx0dte674nyv699r9za5gpe9en
- bc1qfm09jgsh4crvglm3e86ht6s367wldrjausnlzk
- bc1quahz40lxm9e6vrwz998h25nwuf30r5p0e509mf
- 0x24Ea3b6AFa51DC28A9f4dc5b719593cA247208Ab
- 1MzC1ee87XLChJWJzKJGVi98ckAQedsGkP - Wei HuiHui / Octogon Strategies


## Testing

- bc1q88jqm33ptdqvlla7jhgfs578xw9p555ckpd9zr
- bc1qvrlfv4wtvp6eq97kry8z9jfelkzmf33a7mwppn
- 0x222e68AA6658A8067585F19ecCa5440feaa8BB00
- 0xe2282b4ceCAeBAb6051086e99D2e77287b725aC3
- 0x08b8BAE9962714B79c33fF205Cd3501F98A8fdA7
- 0x5579D5cE84fF5ADF5ec7b466d155735958f6902B
- 0xB4F5eb8Bfdf49c95941b42c7e6fE0527d25E06EC
- 0xbaBf32f8b06631eDafd28d105285746C0b58DBe8





## Other DVN Set Ups

1 DVN:
- kelpdao        0x85d456b2dff1fd8245387c0bfb64dfb700e98ef3
- wildgoatcoin   0xc53ac24320e3a54c7211e4993c8095078a0cb3cf
- river          0xb4818bb69478730ef4e33cc068dd94278e2766cb
- merkly         0xdc09f06d11dfc7703bf8f3049e2ccf4507bea1ab
- gas.zip        0x26da582889f59eaae9da1f063be0140cd93e6a4f
- xstar          0xcece2765a5cb28d228c0cf8033c1ee72d31045e0
- omni-x         0x43a1421b40a6feab59850dde01d5662a336d9304
- metalcore      0x3be3f3efc077f8dd519b052fba78515470bc4567
- swell-network  0x1486d39646cdee84619bd05997319545a8575079
- aegis          0xaf12b0ae5a72d7b8a8ec675f3e76e2db56143565

2 DVNs:
- USDT0_to for USDT0
- ethena for USDe
- withAUSD for AUSD
- USDai_Official for USDai/sUSDai
- capmoney_ for cUSD/stcUSD
- SkyEcosystem for USDS
- reservoir_xyz for rUSD/wsrUSD
- infiniFi for iUSD
- ether_fi for weETH
- mETHProtocol for cmETH
- puffer_finance for pufETH

3 DVNs:
- YuzuMoneyX for yzUSD and syzUSD
- fraxfinance for frxUSD, frxETH and others
- PayPal for PYUSD
- global_dollar for USDG
- Theo_Network for thBILL
- MidasRWA for mHYPER
- Neutrl for NUSD

https://x.com/Lodzhal/status/2045667632678846952

https://x.com/senamakel/status/2045609152547086382

