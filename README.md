# StandGroX Autonomous AI

Fully autonomous AI agent for **StandX Perps DEX**, powered by n8n workflows.

StandGroX listens to mentions on X (Twitter), intelligently detects intent, and replies automatically with accurate, natural, and on-brand responses.

## Features

- Real-time mention monitoring
- Smart Intent Detection (Knowledge, Market, Metrics, Analysis, Social)
- Multi-timeframe Technical Analysis
- Live Market Data (BTC, ETH, XAU, XAG)
- Platform Metrics (TVL, APY, OI, User Count)
- Natural Social Interactions (GM/GN, thanks, casual replies)

## 📂 Workflows

| Workflow                    | Description                                      | Status  |
|-----------------------------|--------------------------------------------------|---------|
| WF-00 Orchestrator          | Main brain - Mention + Intent Detection          | Active  |
| WF-10 StandX Knowledge      | General knowledge & product questions            | Active  |
| WF-20 StandX Market         | Market data & price replies                      | Active  |
| WF-30 StandX Metrics        | TVL, APY, OI, Users etc.                         | Active  |
| WF-60 Analysis Reply        | Technical analysis (multi-timeframe)             | Active  |
| WF-50 Social Reply          | Casual & social replies                          | Active  |

## 🚀 How to Use

1. Go to your n8n instance
2. Go to **Workflows** → Click **Import from File**
3. Import all JSON files from the `workflows/` folder
4. Set up the required credentials (Twitter/X, OpenAI)
5. Activate **WF-00 Orchestrator** (other workflows run as sub-workflows)

## 📸 Screenshots

*(Buraya workflow ekran görüntülerini ekleyebilirsin)*

**Örnek:**
![WF-00 Orchestrator](screenshots/wf-00-orchestrator.png)
![WF-60 Analysis](screenshots/wf-60-analysis.png)

## Example Interactions

- `@StandGroX BTC analysis` → Triggers technical analysis  
- `@StandGroX TVL ne kadar?` → Returns live platform metrics  
- `@StandGroX StandX nedir?` → Knowledge base response  
- `gm` or thank you messages → Friendly social reply

---

**Made with ❤️ for the StandX Community**

Feel free to fork and improve.
