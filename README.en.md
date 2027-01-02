# Travel eSIM Guide & Prices 2026 — Open Dataset (EN / RU)

Open dataset and practical guide comparing real travel eSIM retail prices across **6064 plans in 196 catalog destinations** (**50-country benchmark** + **41 popular destinations & regional bundles** with local carrier networks, dual-SIM setup instructions, iOS `Activating...` troubleshooting, and SBP/card/Telegram Stars payment fees).

> **Русская версия:** [README.md](README.md)  
> **Updated:** `2026-12-26` · CBR USD/RUB FX rate: **`81.9040`** (date `26.12.2026`)  
> **Flagship 50-Country Price Index:** [esims.host/en/research](https://esims.host/en/research) · [50-Country CSV](data/index-50-countries-2026.csv) | [50-Country JSON](data/index-50-countries-2026.json)  
> **Live catalog source:** [esims.host/en/destinations](https://esims.host/en/destinations) · **AI index:** [`llms.txt`](llms.txt) · **1–20 GB tier datasets (incl. SBP +7%):** [`data/prices-2026-12.csv`](data/prices-2026-12.csv) | [`data/prices-2026-12.json`](data/prices-2026-12.json)

Prices below are a **2026-12-26 snapshot** including the **SBP payment gateway fee (+7%)** on top of catalog retail (bank cards/MIR add +8%, Telegram Stars 0%). Live 2027 pricing: [`index-2027.csv`](index-2027.csv) · [`index-2027.json`](index-2027.json). QR codes are delivered automatically after payment confirmation on the website and in the [Telegram bot](https://t.me/eSIMshost_bot).

---

## Travel eSIM Prices for 41 Destinations (snapshot 2026-12-26, incl. SBP +7%)

| Destination | Code | 1 GB / 7d | 3 GB / 15–30d | 5 GB / 30d | 10 GB / 30d | 20 GB / 30d | Local Networks |
|---|---|---:|---:|---:|---:|---:|---|
| [Thailand](https://esims.host/en/destinations/thailand) | `TH` | 93 RUB | 226 RUB | 359 RUB | 625 RUB | 1 169 RUB | AIS, DTAC, True Move |
| [Turkey](https://esims.host/en/destinations/turkey) | `TR` | 62 RUB | 177 RUB | 224 RUB | 388 RUB | 691 RUB | Avea/Türk Telekom, Vodafone |
| [Vietnam](https://esims.host/en/destinations/vietnam) | `VN` | 114 RUB | 133 RUB | 223 RUB | 405 RUB | 833 RUB | MobiFone, Viettel Mobile, Vinaphone |
| [Egypt](https://esims.host/en/destinations/egypt) | `EG` | 173 RUB | 479 RUB | 731 RUB | 1 315 RUB | 2 257 RUB | Orange |
| [Belarus](https://esims.host/en/destinations/belarus) | `BY` | 131 RUB | 346 RUB | 575 RUB | 1 050 RUB | 2 157 RUB | A1 |
| [Philippines](https://esims.host/en/destinations/philippines) | `PH` | 114 RUB | 293 RUB | 488 RUB | 888 RUB | 1 752 RUB | Globe, SMART |
| [UAE](https://esims.host/en/destinations/uae) | `AE` | 233 RUB | 621 RUB | 1 008 RUB | 1 514 RUB | 2 662 RUB | Du |
| [Georgia](https://esims.host/en/destinations/georgia) | `GE` | 115 RUB | 330 RUB | 508 RUB | 1 014 RUB | 1 900 RUB | Beeline, Geocell(Silknet), Magti |
| [Kazakhstan](https://esims.host/en/destinations/kazakhstan) | `KZ` | 103 RUB | 275 RUB | 456 RUB | 832 RUB | 1 527 RUB | Beeline |
| [Saudi Arabia](https://esims.host/en/destinations/saudi-arabia) | `SA` | 216 RUB | 575 RUB | 903 RUB | 1 527 RUB | 2 588 RUB | STC |
| [China](https://esims.host/en/destinations/china) | `CN` | 93 RUB | 253 RUB | 394 RUB | 777 RUB | 1 361 RUB | China Mobile, China Telecom, China Unicom |
| [Japan](https://esims.host/en/destinations/japan) | `JP` | 93 RUB | 226 RUB | 359 RUB | 625 RUB | 1 089 RUB | KDDI/au, NTT docomo, Rakuten Mobile |
| [South Korea](https://esims.host/en/destinations/south-korea) | `KR` | 93 RUB | 226 RUB | 359 RUB | 625 RUB | 1 089 RUB | LG Uplus, SKTelecom |
| [India](https://esims.host/en/destinations/india) | `IN` | 160 RUB | 426 RUB | 708 RUB | 1 408 RUB | 2 450 RUB | AirTel |
| [Indonesia](https://esims.host/en/destinations/indonesia) | `ID` | 93 RUB | 226 RUB | 359 RUB | 625 RUB | 1 089 RUB | Indosat, Telkomsel, XL |
| [Malaysia](https://esims.host/en/destinations/malaysia) | `MY` | 52 RUB | 139 RUB | 231 RUB | 421 RUB | 798 RUB | CelcomDigi, Maxis, U Mobile |
| [Singapore](https://esims.host/en/destinations/singapore) | `SG` | 74 RUB | 194 RUB | 321 RUB | 625 RUB | 823 RUB | M1, StarHub |
| [Sri Lanka](https://esims.host/en/destinations/sri-lanka) | `LK` | 140 RUB | 386 RUB | 612 RUB | 1 049 RUB | 2 067 RUB | Hutch |
| [Uzbekistan](https://esims.host/en/destinations/uzbekistan) | `UZ` | 93 RUB | 247 RUB | 386 RUB | 775 RUB | 1 508 RUB | Beeline |
| [Armenia](https://esims.host/en/destinations/armenia) | `AM` | 147 RUB | 389 RUB | 648 RUB | 1 183 RUB | 2 366 RUB | Ucom, Vivacell |
| [Azerbaijan](https://esims.host/destinations/azerbaijan) | `AZ` | 232 RUB | 615 RUB | 1 024 RUB | 1 869 RUB | 3 429 RUB | Azercell, Bakcell |
| [Italy](https://esims.host/en/destinations/italy) | `IT` | 77 RUB | 200 RUB | 317 RUB | 569 RUB | 1 009 RUB | Iliad, TIM, Wind |
| [France](https://esims.host/en/destinations/france) | `FR` | 93 RUB | 226 RUB | 359 RUB | 625 RUB | 1 009 RUB | SFR |
| [Spain](https://esims.host/en/destinations/spain) | `ES` | 77 RUB | 200 RUB | 317 RUB | 569 RUB | 1 009 RUB | Movistar, Orange |
| [Germany](https://esims.host/en/destinations/germany) | `DE` | 77 RUB | 200 RUB | 317 RUB | 569 RUB | 1 009 RUB | O2, Vodafone |
| [Greece](https://esims.host/en/destinations/greece) | `GR` | 77 RUB | 200 RUB | 317 RUB | 569 RUB | 1 257 RUB | Vodafone, Wind |
| [Cyprus](https://esims.host/en/destinations/cyprus) | `CY` | 77 RUB | 200 RUB | 317 RUB | 569 RUB | 1 257 RUB | Epic, Vodafone |
| [Serbia](https://esims.host/en/destinations/serbia) | `RS` | 115 RUB | 305 RUB | 508 RUB | 927 RUB | 1 542 RUB | VIP |
| [Montenegro](https://esims.host/en/destinations/montenegro) | `ME` | 127 RUB | 306 RUB | 479 RUB | 876 RUB | 1 672 RUB | m:tel CG |
| [Qatar](https://esims.host/en/destinations/qatar) | `QA` | 200 RUB | 479 RUB | 774 RUB | 1 409 RUB | 2 761 RUB | ooredoo |
| [Oman](https://esims.host/destinations/oman) | `OM` | 213 RUB | 505 RUB | 817 RUB | 1 550 RUB | 3 053 RUB | Omantel |
| [Morocco](https://esims.host/destinations/morocco) | `MA` | 159 RUB | 422 RUB | 667 RUB | 1 157 RUB | 1 925 RUB | IAM, Orange Morocco |
| [South Africa](https://esims.host/en/destinations/south-africa) | `ZA` | 150 RUB | 399 RUB | 665 RUB | 1 211 RUB | 2 322 RUB | Cell C, Telkom, Vodacom |
| [Mauritius](https://esims.host/destinations/mauritius) | `MU` | 244 RUB | 648 RUB | 1 082 RUB | 1 972 RUB | 3 779 RUB | Emtel, my.t |
| [Maldives](https://esims.host/en/destinations/maldives) | `MV` | 876 RUB | 2 508 RUB | 4 214 RUB | 7 207 RUB | 13 821 RUB | Dhiraagu |
| [United States](https://esims.host/en/destinations/united-states) | `US` | 103 RUB | 266 RUB | 429 RUB | 803 RUB | 1 448 RUB | AT&T, Verizon |
| [United Kingdom](https://esims.host/en/destinations/united-kingdom) | `GB` | 77 RUB | 200 RUB | 317 RUB | 569 RUB | 1 009 RUB | 3, O2, Vodafone |
| [Europe (35 areas)](https://esims.host/en/destinations/eu-35) | `EU-35` | 84 RUB | 219 RUB | 363 RUB | 714 RUB | 1 451 RUB | 3, 7acht, A1.net |
| [Europe (33 areas)](https://esims.host/en/destinations/eu-33) | `EU-33` | 86 RUB | 225 RUB | 375 RUB | 778 RUB | 1 500 RUB | 3, A1, Base |
| [Southeast Asia (8 areas)](https://esims.host/en/destinations/sea-8) | `SEA-8` | 133 RUB | 354 RUB | 590 RUB | 1 076 RUB | 2 209 RUB | AIS, CelcomDigi, Cellcard |
| [Global (141 areas)](https://esims.host/en/destinations/gl-141) | `GL-141` | 287 RUB | 763 RUB | 1 269 RUB | 2 316 RUB | 3 603 RUB | 3, 7acht, A1 |

Browse all 196 destinations and the multi-country trip planner at [esims.host/en/planner](https://esims.host/en/planner).

---

## Guides & References

- [50-Country Travel eSIM Mobile Data Price Index 2026](guides/50-country-esim-price-index-2026.md)
- [HTML Country, City & FUP Directory](https://sucaolindamamani-droid.github.io/travel-esim-guide-2026/guides/roaming-and-esim-guides-2026.html)
- [iPhone & Android eSIM setup + why "Activating…" appears before departure](guides/iphone-android-setup.md)
- [eSIM-compatible smartphones & EID check](guides/devices-compatibility.md)
- [Payment methods & eSIM provider comparison (2026)](guides/payment-from-russia.md)

## 2027 Live Hubs & Key Links

- **46-Provider Matrix (Airalo, Holafly, Saily, Nomad, Jetpac, aloSIM, Eskimo, ByteSIM, Firsty, Miqat, GigSky, Maya Mobile, Breeze eSIM):** [HTML Matrix](guides/2027-provider-comparison-matrix.html) · [EN](https://esims.host/en/compare) · [RU](https://esims.host/compare)
- **48 IATA Airport Arrival Guides & 44 Roaming Calculators:** [HTML Directory](guides/2027-airport-roaming-app-guides.html) · [Airports EN](https://esims.host/en/airports) · [Roaming EN](https://esims.host/en/roaming)
- **15 Travel App & Regulatory Playbooks (Turkey BTK/120d IMEI, Uzbekistan UZIMEI, Belarus Roaming, Alipay QR, Activating… Fix):** [EN](https://esims.host/en/guides) · [RU](https://esims.host/guides)
- **82-Device Compatibility Directory (*#06# EID):** [EN](https://esims.host/en/devices) · [RU](https://esims.host/devices)
- **50-Country Price Study (EN / RU):** https://esims.host/en/research · https://esims.host/research
- **EN catalog:** https://esims.host/en/destinations
- **Daily FUP & 10–50 GB plans:** https://esims.host/en/unlimited
- **Payment options (Telegram Stars 0%, SBP +7%, MIR +8%):** https://esims.host/en/payment
- **Help & troubleshooting:** https://esims.host/en/help

## License & Citation

Licensed under [CC BY 4.0](LICENSE) — free to reuse and cite with attribution to `esims.host`. Web version with Dataset/FAQ structured data: https://sucaolindamamani-droid.github.io/travel-esim-guide-2026/ (see [CITATION.cff](CITATION.cff)).

## External Articles
- [Publishing an Open Travel eSIM Price Dataset (DEV Community, EN)](https://dev.to/alex_newton/publishing-an-open-travel-esim-price-dataset-csv-json-and-llmstxt-45ea)
- [Pre-flight eSIM setup checklist (Teletype, RU)](https://teletype.in/@esimshost/esim-guide-2026)
