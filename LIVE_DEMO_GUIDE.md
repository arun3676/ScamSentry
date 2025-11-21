# ScamSentry Live Guardian - Demo Guide

## 🎯 What You're Seeing

**ScamSentry Live Guardian** is a clean, professional Gradio interface that showcases the autonomous Web3 security agent in real-time.

## 🎨 Design Specifications

- **Background**: Pure white (#ffffff)
- **Accent Color**: Dark gunmetal gray (#1e293b)
- **Alert Color**: Red (#ef4444) for scam detections
- **No purple, no gradients, no AI slop** ✅

## 🏗️ Interface Layout

### 1. Title Section
```
ScamSentry — Autonomous Web3 Guardian
```
Large, bold, professional heading in gunmetal gray.

### 2. Input Area
- **Textbox**: "Enter wallet address to protect (e.g. 0x123...)"
- **Button**: "Add Wallet & Activate Protection" (gunmetal background, white text)

### 3. Live Status Box (The Money Shot 💰)
**Height**: 600px scrolling area
**Content**: Real-time logs with sponsor branding:

```
🟦 Tavily Search → Found 12+ fresh phishing sites matching pattern
🐼 Lightpanda Cloud → Visiting https://claim-rewards.io in stealth mode...
🐼 Lightpanda Cloud → Screenshot captured, analyzing visual threats
🛡️ TRM Labs → Risk Score: 94/100 | 🟥 Redis VL → 3 similar scams found
🟣 Sanity → Scam report logged permanently to GROQ-powered CMS
🔒 mcptotal.ai → Emergency revoke executed via secure MCP firewall
🚨 SCAM DETECTED – USER SAVED! All sponsors activated successfully.
```

### 4. Visual Evidence Gallery
- **Lightpanda Screenshots**: Auto-populated with base64 images
- Updates every 2 seconds when new screenshots are captured

### 5. Stats Footer
```
Wallets Protected: 1 | Scams Blocked Today: 12 | Status: HUNTING LIVE 📡
```

## 🚀 How to Use

### Start the Demo

1. **Launch Gradio Interface**:
   ```bash
   python src/live_guardian.py
   ```
   Opens at: http://localhost:7860

2. **Start the Agent** (in another terminal):
   ```bash
   npx ts-node src/agent.ts
   ```

3. **Interact**:
   - Enter a wallet address (e.g., `0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb`)
   - Click "Add Wallet & Activate Protection"
   - Watch the live logs populate in real-time
   - See screenshots appear in the gallery

## 🧪 Testing Checklist

### ✅ Completed Tests

1. **Gradio App Structure**
   - ✅ All imports working
   - ✅ State loading functional
   - ✅ Log generation working
   - ✅ Stats display working
   - ✅ Screenshot decoding ready

2. **Agent Tools**
   - ✅ Tavily Search (real API working)
   - ✅ Lightpanda Cloud (real CDP connection working)
   - ✅ TRM Labs (mock with realistic data)
   - ✅ Redis VL (mock with vector similarity)
   - ✅ Sanity CMS (real API - scam reports saved)
   - ✅ mcptotal.ai (mock with secure response)

3. **Integration**
   - ✅ Agent writes to `dashboard_state.json`
   - ✅ Gradio reads state every 1 second
   - ✅ Logs update in real-time
   - ✅ Screenshots extracted from Lightpanda responses
   - ✅ Stats update dynamically

## 🎬 Demo Flow

1. **Idle State**: Agent scanning mempool and social feeds
2. **Trigger Detected**: Suspicious URL/contract found
3. **Investigation Phase**:
   - 🟦 Tavily searches for scam evidence
   - 🐼 Lightpanda visits the site stealthily
   - 🛡️ TRM Labs checks blockchain intelligence
   - 🟥 Redis VL finds similar known scams
4. **Decision Phase**: LLM synthesizes all evidence
5. **Action Phase**:
   - 🟣 Sanity logs the scam permanently
   - 🔒 mcptotal.ai revokes malicious approvals
   - 🚨 User saved banner appears

## 📊 Sponsor Visibility

Every tool call is clearly branded with emojis and names:
- **Tavily**: 🟦 Real-time web search
- **Lightpanda**: 🐼 Stealth browser automation
- **TRM Labs**: 🛡️ Blockchain intelligence
- **Redis**: 🟥 Vector similarity search
- **Sanity**: 🟣 Permanent scam database
- **mcptotal.ai**: 🔒 Secure MCP firewall

## 🔧 Technical Stack

- **Frontend**: Gradio 6.0.0 (Python)
- **Backend Agent**: TypeScript + Node.js
- **State Management**: JSON file (`dashboard_state.json`)
- **Real-time Updates**: Gradio Timer components (1-2 second intervals)
- **APIs Used**:
  - Tavily Search API (real)
  - Lightpanda Cloud CDP (real)
  - Sanity CMS API (real)
  - TRM Labs (mock - integration ready)
  - Redis VL (mock - integration ready)
  - mcptotal.ai (mock - integration ready)

## 🎯 Key Features

1. **Real-time Log Streaming**: See every tool activation as it happens
2. **Visual Evidence**: Screenshots from Lightpanda appear in gallery
3. **Professional Design**: Clean, no-nonsense interface
4. **Sponsor Branding**: Every tool clearly labeled with emoji + name
5. **Live Stats**: Dynamic counters for wallets protected and scams blocked
6. **Autonomous Operation**: Agent runs 24/7 in background

## 🐛 Troubleshooting

### Gradio won't start
```bash
pip install --upgrade gradio Pillow
```

### Agent not running
```bash
npm install
npx ts-node src/agent.ts
```

### Logs not updating
- Check `dashboard_state.json` exists
- Verify agent is writing logs (check console output)
- Refresh browser

### Screenshots not appearing
- Lightpanda requires API key in `.env`
- Falls back to mock mode if key missing
- Check `latest_screenshot` field in state file

## 📝 Files Created

1. `src/live_guardian.py` - Main Gradio interface
2. `requirements.txt` - Python dependencies
3. `test_gradio.py` - Gradio app structure tests
4. `test_agent_quick.ts` - Agent tools verification
5. `LIVE_DEMO_GUIDE.md` - This guide

## 🎉 Success Criteria

- ✅ Clean white background with gunmetal accents
- ✅ No purple, no gradients, no cute shit
- ✅ Live logs with sponsor names highlighted
- ✅ Real-time updates every 1-2 seconds
- ✅ Screenshot gallery working
- ✅ Stats footer displaying correctly
- ✅ All tools working (real or mock)
- ✅ Agent runs autonomously
- ✅ Professional, demo-ready interface

---

**Status**: 🟢 FULLY OPERATIONAL

**Demo URL**: http://localhost:7860

**Agent Status**: 🔴 HUNTING LIVE
