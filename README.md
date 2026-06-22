# StandGroX Autonomous AI

Fully autonomous AI agent for **StandX Perps DEX** powered by n8n workflows.

StandGroX listens to mentions on X (Twitter), detects intent intelligently, and replies automatically with natural and accurate answers.

## Workflows

- **WF-00 Orchestrator** → Main Orchestrator (Intent Detection)
- **WF-10 StandX Knowledge** → Knowledge & Product Questions
- **WF-20 StandX Market** → Market Data (BTC, ETH, XAU, XAG)
- **WF-30 StandX Metrics** → Platform Metrics (TVL, APY, OI, Users)
- **WF-60 Analysis Reply** → Technical Analysis
- **WF-50 Social Reply** → Social Replies (GM, Thanks, etc.)

## How to Use

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Import all JSON files from the `workflows/` folder
4. Add your Twitter/X and OpenAI credentials
5. Activate **WF-00 Orchestrator**

## Screenshots

All screenshots are available in the `screenshots/` folder.

---

**Made with ❤️ for StandX**

Feel free to fork and improve.

