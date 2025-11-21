# ScamSentry - Deployment Guide

## Quick Start
```bash
npx ts-node src/agent.ts
```
Then open http://localhost:3000 in your browser.

## Project Structure
- `src/agent.ts` - Main agent and HTTP server
- `src/tools.ts` - Analysis tools integration
- `index.html` - Web dashboard
- `package.json` - Node.js dependencies
- `.env` - Environment variables

## Features
- Single-run wallet analysis
- Real-time log streaming
- Cinematic demo delays
- Click-to-clear terminal
- Automatic state reset on refresh

## Usage
1. Enter a wallet address
2. Click "START ANALYSIS"
3. Watch real-time analysis logs
4. Click terminal or "NEW ANALYSIS" to clear and start fresh

## Dependencies
- Node.js
- TypeScript
- HTTP server built-in
