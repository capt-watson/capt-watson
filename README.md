<p align="center">
  <img src="./banner.png" alt="Capt. Shekhar Upadhyay — Master Mariner & Quant Algorithmic Trader" width="100%" />
</p>

# Capt. Shekhar Upadhyay ⚓📈

**Master Mariner · 40+ years in the markets · building my own quant trading system in Python**

> Four decades on tankers and in the markets taught me the same lesson twice:
> respect the weather, keep a proper watch, and never let greed set the course.
> Now I'm teaching a machine that discipline.

---

## 🧭 About me

- 🚢 Former merchant navy captain: Norwegian and British tankers; Hong Kong container and bulk carriers.
- 📈 Intraday trader of NIFTY weekly options, using Smart Money Concepts: order blocks, liquidity sweeps, breaks of structure.
- 🔭 Building **QuantTradingSystem** (private): a research platform for the Indian market to test my own trading rules with real costs before any money goes live.
- 🎓 Mentoring young Indians who want a career at sea.
- 💬 Ask me about: market structure, why costs decide whether a strategy survives, data you can trust, and life on the bridge.
- ⚡ Fun fact: I spent days teaching a local speech model the difference between "FBG" and "FVG", before realising a cloud model that simply reads my codebase gets it right first time.

---

## 🛠️ What I'm building

```mermaid
flowchart TB
    subgraph Research ["1. Data & Research Pipeline"]
        direction LR
        A[Broker APIs<br/>Sahi · Fyers] --> B[(Raw store<br/>never edited)]
        B --> C[Cleaning &<br/>exchange calendar]
        C --> D[Market structure<br/>ORB · OB · sweeps · BoS]
        D --> E[Backtester<br/>costs + out-of-sample]
        E --> F[Reports]
    end

    subgraph Live ["2. Live Operations (Later)"]
        direction LR
        G[Execution] -.telemetry.-> H[Telegram Bot<br/>Fills · P&L · Health]
    end

    F -.later.-> G
```

**Progress**
- [x] 9 years of 1-minute history for 49 NSE stocks, imported with checksums
- [x] Daily data top-ups from the broker API (market-data scope only)
- [x] Cost model matching the broker's contract notes to the paisa
- [x] NSE trading calendar: holidays, special sessions and session times, checked against every stored trading day
- [ ] Market-structure detectors (opening range, order blocks, sweeps, BoS/CHoCH)
- [ ] Event-driven backtester with brokerage, taxes, slippage and a sealed out-of-sample period
- [ ] Execution: only after 50–100 more logged manual trades

**Standing orders** (the ship's rules for this system)
1. No machine ever deletes data. Raw data is never edited.
2. Every backtest pays brokerage, taxes and slippage.
3. The out-of-sample period stays sealed until the end.
4. No live order without the captain's explicit command.

**Course:** Indian cash market → F&O → forex, NYSE and gold.

---

## 💻 Tools on the bridge

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Parquet](https://img.shields.io/badge/Apache%20Parquet-50ABF1?style=for-the-badge&logo=apache&logoColor=white)
![Pytest](https://img.shields.io/badge/pytest-%230A9EDC.svg?style=for-the-badge&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white)
![Claude](https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

---

## 🌐 Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/shekhar-upadhyay-0b9853175)
[![Stack Overflow](https://img.shields.io/badge/-Stackoverflow-FE7A16?logo=stack-overflow&logoColor=white)](https://stackoverflow.com/users/13491285)
[![Quora](https://img.shields.io/badge/Quora-%23B92B27.svg?logo=Quora&logoColor=white)](https://quora.com/profile/Larry-Westman)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:shekhar.upadhyay@icloud.com)
![Discord](https://img.shields.io/badge/Discord-shiv__parvati-5865F2?logo=discord&logoColor=white&labelColor=5865F2)
[![Telegram](https://img.shields.io/badge/Telegram-FNO__TradEbot-26A5E4?logo=telegram&logoColor=white&labelColor=26A5E4)](https://t.me/FNO_TradEbot)

---

## 📊 GitHub stats

![](https://github-readme-stats.shion.dev/api?username=capt-watson&theme=dark&hide_border=false&count_private=true)
![](https://github-readme-stats.shion.dev/api/top-langs/?username=capt-watson&theme=dark&hide_border=false&layout=compact)
![](https://streak-stats.demolab.com/?user=capt-watson&theme=dark&hide_border=false)

![](https://komarev.com/ghpvc/?username=capt-watson&icon=0&color=0)

*Fair winds and following seas.* ⚓
