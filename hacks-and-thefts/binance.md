# Binance

Date:: 2026-10-29

Time:: 20:05 UTC (EVM 20:20)

Amount Stolen:: $6,360,000,000

---


## Details


### Binance Initial Report

- September 2026: Engineer B was recruited on a job platform by a fake company. After two interviews, B cloned a malicious "assignment" repo onto a work computer. It swapped the real `pyenv` for a malicious one, and endpoint protection missed it.

- October 20: From B's machine, the attacker used an internal AI tool to take over Engineer A and Engineer C. A's computer had a container deployment token.

- October 29 17:15 – 19:56: The attacker logged into C's computer, used A's credentials to deploy a container, and ran the script that reached the wallet signing service.

- 20:05 UTC: Transfers begin. The attacker also used the signing service to approve EIP-7702 delegations on a hot wallet, so halting withdrawals didn't stop the drain. The last transfer landed at 23:56 UTC and the delegation was cleared at 00:10 UTC.

- Binance puts it at ~$6.34B taken and ~$2.85B frozen or intercepted, and is covering the loss itself.

- [Source: Binance](https://x.com/binance/status/2117626126214504729), 2026-11-03


### Attribution

- 2026-10-31: The FBI attributed the theft to TraderTraitor and published 628 addresses.
- [Source: FBI](https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack)

- 2026-11-05: SEAL releases various IOCs associated with TraderTraitor, including CITA Labs.
- [Source: SEAL](https://radar.securityalliance.org/tradertraitor-vs-contagious-interview-a-look-at-binances-initial-incident-report/)

- 2026-11-12: The DOJ said more than $2.7B was frozen, with court approval to seize or restrain over $1.2B of it.
- [Source: DOJ](https://www.justice.gov/usao-cdca/pr/justice-department-announces-actions-disrupt-north-koreas-massive-theft-cryptocurrency)

- 2026-12-17: The FBI warned that TraderTraitor had run CITA Lab as a front since at least late July. The notice doesn't name Binance. Domains: citalab[.]com, citalab[.]net, git.citalab[.]com, git.citalab[.]net
- [Source: FBI / IC3](https://www.ic3.gov/PSA/2026/PSA261217)

- 2026-12-21: The fake company was "CITA Lab". Binance confirmed this to Bloomberg. The recruiter first reached the engineer on MaiMai.
- [Source: Bloomberg](https://www.bloomberg.com/news/articles/2026-12-18/the-mystery-firm-behind-a-record-6-3-billion-heist-at-binance)




## Further Reading

- https://radar.securityalliance.org/tradertraitor-vs-contagious-interview-a-look-at-binances-initial-incident-report/
- https://t.me/specterinvestigation/237
- https://therecord.media/fbi-blames-tradertraitor-for-binance-hack
- https://www.bloomberg.com/news/articles/2026-12-18/the-mystery-firm-behind-a-record-6-3-billion-heist-at-binance
- https://www.elliptic.co/insights/binance-largest-hack-in-history/
- https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack
- https://www.ic3.gov/PSA/2026/PSA261217
- https://www.insurancejournal.com/news/international/2026/12/21/896612.htm
- https://www.justice.gov/usao-cdca/pr/justice-department-announces-actions-disrupt-north-koreas-massive-theft-cryptocurrency
- https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history
- https://www.wsj.com/finance/currencies/binance-founder-says-exchange-may-be-victim-of-biggest-ever-crypto-heist-24a82e5f
- https://x.com/_RichardTeng/status/2116072080525656150
- https://x.com/banteg/status/2115913787714712043
- https://x.com/binance/status/2115993361517891592
- https://x.com/binance/status/2116089661408108712
- https://x.com/binance/status/2117626126214504729
- https://x.com/jessicasmw/status/2116052716132970889
- https://x.com/jony_levin/status/2116020833227587637
- https://x.com/tanuki42_/status/2115997720980902014
- https://x.com/tanuki42_/status/2116030971925475471



## Onchain

- 0x5227f603C1eE34CE3C06eFe6477003BDfCCB2f8c - Direct Theft
- bc1q0mtc2f5agpkvlq6hhahmfr3hlr55kyfjhl2mnm - Direct Theft
- AffzFDKZbyMiU11zmVBoAqD25ugpr7xoWWyRyGigBEaU - Direct Theft
- TG5iBMQPrDzJJAUM8GMVBf1hRaJ1wvzsGi - Direct Theft
- TPBkSjkCMn2ckrMuAP8n2J1jdjbw76bKN4 - Direct Theft
- TCzBTkqn66yApqbYoPezaEQosM5DAd7Y62
- rK21t6nGLy4MNDqhvy3pGwcLFy25qgfzMx
- efd224256518a7cacd209867963276efed302a8e222c013c43f4b1bd369ae5af

- 0x9749292D74Fd460982d0912eA9515EA24736C762
- 0x0Ddf0480016e6bCb2C1F5d190D221FBA1320697e
- 0x8d53903625b8e839b9DF4bd28B0EFb1CD6b8639A
- 0x77EDEf23FBd05921c26FE29fcc3A65e14D2ac3eb
- 0x811f15855476156ebf86ba3b84fafb8ceaa4e84c
- 0x8532fa14acaf483729c449b8458aeddb900543d4
- 0x7f9DC988B46336aD536828fAD50fa8fA1E5415E3
- 0xc887aF690E0301CD4edBbCe8F8d31b4EC65B286A
- 0xA97bF7836F8A08F9Ed91D41453D371493FAE8d10 New Direct Theft
- 0xE7024aB80143b1EF843EFE6a58368696Cb87958d RLUSD
- 0xccbef95633adb5cd2b5038db5a38d77e726ca263
- 0x7c8601d4645b93cea45f71e118a729332e6b5ca0
- 0x7aa4d3029e4c6a8e916300014ad95b6d6c03bfd1
- 0x63e842b054bd624a465454d533c33f573e9c6fae
- 0x19bee294a6daab49c9e5ab69a5da6c035c70f2bf
- 0xb171ca86f82070282138352ff7111b494060c8c3
- 0x897c80d1a9729e94460e2bd93178bd5215158df3

- bc1qdyy9q2lrnn5qh3ju996pgt95eesvc38lppdewn
- bc1qxg0l4p6xc50zuv9cl5f0l0wmaxjpg8wcy7s9ra
- bc1q0ts8gaf9ht0rr4u02hr56f8thndqsc4kmkmfv3
- bc1qhuq4genel5cuj00p7ggn30dwnzzjsw8mz3z2je
- bc1qt8mrl9uchasf7pqhwlz6ezm9g44x7xj0vs6zqz
- bc1qjwdw6vrzq4vf6hckutvx4ucj86awwv99mxnz7w
- bc1qs3aej5tmcdz0vctz8y9rjcxtxg8v5385577s56
- bc1qdfhmlrdvg4tm87zjl0vyf0xflp5ql50q3g88gw
- bc1qsmvvvvya6ak2gmsjcxc06ns7yrsx7q4x492vf2
- bc1qn43ejagzgxgle394ynmv5sv3f9ydc48qme7t02
- bc1q96qkjsye5qruf9yksqdqg09lzdmur7wau2ga6u
- bc1qepc70u3u476vgvg3hfcwjgu4mecxe2uchs4lag
- bc1qk8kpt0suefus8zz3fp78w8993frc5x97w423wl
- bc1qm2j6v3247khlwzxl7p9vqnfkghcllyhv9wjaat
- bc1qz8hdwv8gmml0u96dsvnzsagz6krjyzxmgxupdp
- bc1qvws6kh5vjf7apg7f82wd5av8w2gmfj2zxkm8jc
- bc1qxrxujwxfnvz040jw76d26zhjdg5jura7hs968s
- bc1qrsrh56k4rpal88w0xpjuul0m78ud62akcwue5e
- bc1qrg025e2pgx0rwya2kpgtj30972p64jt0hn6zyt
- bc1qnq6jj9jmlf3945m3l8s0kxnqehrsga300k8t3s
- bc1qs6xnmhar38z44g2za93pv8ygdcwurrh8l87w3v
- bc1qm8v88m5fy6kuq9myva2eemwycxqd3e0zcrs2l8
- bc1qg3nrzpuvq2pxqx74tcrywr09dc208ze96n3t53
- bc1qf5cyvv9w50tx9xx9s3xwsne0z87wvjj9l8a35u
- bc1qalwnl7dtaa73fsq5tyn0ghfy3fgfpqkt69tca8
- bc1q63qrfrpsg5hh0zzn3kp2xx9vljl7dq7tatsjxp
- bc1q42flhayrzy3zh8lkyevw8qcjduurt9a35wlsyx
- bc1q2wvz0kcsn4hqmajwtey30ud27fl25w8pveznn6


### Testing

- 0x756014e45e210fbdd9998822941b3bb17248c1dd  TORNADO IN
- TRQwPUXnP6dr3HmRi9uiTTtApaVb1xMqM1  TORNADO IN
- 0xe4f9070e1316de2988fc6f869fead8fb99cc74cd  TORNADO OUT
- 0x7c8601d4645b93cea45f71e118a729332e6b5ca0  TORNADO OUT
- 0xfd41da53d1175b29d40599a0e63545067f58f408  TORNADO OUT
- 0x43aedb9bad6219677a2c8d6858321c16988404bd  Testing
- 0x9c29ba2de4b2d6c3630685650663cfe7b70dbb6b  Testing
- 0x837810e3be7a3e89c570e7a01a13d3b566aafbc3  Testing
- 0x24a4ae3674f08b70665fcb91f2aa6ad204aba4de  Testing
- 0xa2e0cd4123cf4463cf43685232142d680e9994f5bd29f0540bf977a158216c4c Testing



### Overlaps

Binance <> Phemex   
- https://x.com/evilcos/status/2116022700485554587    
- https://x.com/MistTrack_io/status/2116021647279005841

Binance <> Bitget   
- https://x.com/chainalysis/status/2116025255965999217    

Binance <> Bitget   
- https://x.com/zachxbt/status/2116030284261179538    



### Freezes

Tether
- https://x.com/paoloardoino/status/2115918000373346709

Circle  
- https://x.com/jerallaire/status/2115916207463481846

Ripple
- https://x.com/heyibinance/status/2115928691045982577

AAVE pause  
- https://x.com/aave/status/2115937863162339637

SAND just clawed back their SAND    
- https://etherscan.io/tx/0x0a68d2f422c51c5a9261a098f92d8c551445ffe8b20fbb86770704be2cab06a8

USDT0 just froze 6.18m USDT0 on @0xPolygon tied to the Binance Exploit. 
- https://x.com/zerolore/status/2115950609258217730?a=neqVLR6NCxYueEg6efs&s=20

Arb ~$30.5M  
- 0x3E2bf1ac6bf0934BBba6456C341c2EcbCED632d5 
- 0xb69c81774f507d46ce776aeaed8b4d31df96dd66ce6fd05073481011835355d6  
- https://t.me/investigations/371
- https://x.com/arbitrum/status/2115961730920841644

$3m BEAM    
- https://x.com/potatoz4u/status/2115924790959657411

Kite
- https://x.com/ChiZhangData/status/2116048007389212738

Oopsies 
- https://x.com/spreekaway/status/2116034505396162885

$2.8 billion so far 
- https://t.me/specterinvestigation/236



