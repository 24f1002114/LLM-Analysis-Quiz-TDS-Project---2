---
title: LLM Quiz Solver
emoji: 🤖
colorFrom: blue
colorTo: green
sdk: docker
pinned: false
license: mit
---

# LLM Quiz Solver – Autonomous Agent for IITM TDS Project

Autonomous agent that solves IIT Madras TDS LLM Analysis Quiz using OpenAI-compatible APIs.

## Features

- Autonomous quiz solving across multiple URLs
- Web scraping with Playwright
- Data processing (CSV, PDF, JSON)
- Code execution and visualization
- Powered by OpenAI-compatible LLM APIs

## Configuration

Add these secrets in your Space Settings → Variables and secrets:

- `AIPIPE_API_KEY` - Your API key
- `AIPIPE_BASE_URL` - API base URL (e.g., `https://aipipe.org/openai/v1`)
- `MODEL_NAME` - Model name (e.g., `gpt-4o-mini`)
- `EMAIL` - Your email
- `SECRET` - Your secret key

## Deployment

This Space uses Docker for deployment. The application will automatically start on port 7860.

## API Usage

### POST `/solve`

```bash
curl -X POST http://localhost:7860/solve \
  -H "Content-Type: application/json" \
  -d '{
    "email": "your_email@ds.study.iitm.ac.in",
    "secret": "your_secret",
    "url": "https://tds-llm-analysis.s-anand.net/demo"
  }'
```

### GET `/healthz`

Health check endpoint returns uptime status.

## License

MIT License - see LICENSE file for details.

**Built with 🤖 AI, 💡 Intelligence, and ☕ Coffee**

</div>
