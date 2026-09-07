# 🚀 Welcome to Awesome Solana Trading Bots & Tools

An open-source curated list of high-performance Solana trading software, automated arbitrage engines, Model Context Protocol (MCP) servers, and autonomous AI trading frameworks.

---

## 📌 Why This List Was Created

The Solana ecosystem moves at ultra-high speed, with slot times averaging ~400ms and decentralized exchanges processing thousands of transactions per second. Finding secure, battle-tested, and actively maintained execution tools can be difficult due to fragmented codebases and outdated repositories.

This list was created to:
* **Curate High-Quality Codebases:** Filter through thousands of repositories to highlight actively maintained, production-grade tools.
* **Reduce Latency & Technical Overhead:** Categorize projects by architecture—from low-latency Rust/Anchor MEV engines to high-level TypeScript SDKs.
* **Bridge AI and On-Chain Execution:** Track emerging Model Context Protocol (MCP) servers and autonomous AI agents designed for automated web3 interaction.
* **Promote Open-Source Security:** Provide direct access to source code for auditability, custom modification, and safe deployment.

---

## 📖 About This List

This repository serves as a centralized index for developer resources and programmatic execution tools on Solana. 

### Key Categories Included:
* **🤖 AI Agents & MCP Interfaces:** Frameworks enabling Large Language Models (LLMs) and autonomous agents to execute on-chain swaps, evaluate liquidity, and manage wallets.
* **⚡ High-Frequency MEV & Bundlers:** Jito block engine integrations, MEV searcher clients, and transaction bundlers.
* **🔄 Cross-DEX & Arbitrage Bots:** Atomic circular and spatial arbitrage programs targeting Raydium, Orca Whirlpools, Meteora DLMM, and Pump.fun.
* **📈 Protocol Trading & Keepers:** Automated market makers, perpetual DEX liquidation keepers, and Jupiter Aggregator CLI tools.
* **🛠️ Core Infrastructure:** Foundational libraries and SDKs maintained by core protocol engineering teams.

---

## 🛠️ How to Use This List

1. **Browse by Category:** Navigate through the index on the main page or sidebar to find tools matching your specific trading strategy.
2. **Assess Hardware & Latency Requirements:**
   * **Low-Spec PCs / Standard Connections:** Focus on **MCP Servers**, **Jupiter CLI wrappers**, and **Orca/Meteora Liquidity Rebalancers**. These delegate route-finding and heavy computation off-device.
   * **Dedicated Cloud Infrastructure (VPS):** Select **Rust-native MEV engines** and **gRPC Jito Bundler bots** requiring sub-millisecond execution times.
3. **Verify Upstream Code:** Review the source code, open issues, and star history before deploying capital or connecting mainnet private keys.
4. **Automate & Sync:** Use our included CI/CD workflows to keep your local forks updated with upstream changes automatically.

---

## 🤝 Contributing

Have you built or found an outstanding Solana trading tool or MCP server? Contributions are welcome! 

Please read the submission guidelines:
* Repositories must be open-source with an explicit license (MIT, Apache 2.0, etc.).
* Projects must be actively maintained and pass standard security checks.
* Include a concise, objective description without promotional fluff.