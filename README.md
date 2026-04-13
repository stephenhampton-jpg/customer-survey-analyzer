# Customer Survey Analyzer

An AI-powered web app that analyzes customer survey feedback and generates business insights instantly.

Built as a portfolio project for a CS Business with AI pathway.

## Features

- Paste any customer feedback and get instant AI analysis
- Sentiment breakdown (positive / neutral / negative)
- Extracts key themes customers love and pain points
- Generates actionable business recommendations
- Executive summary — ready to share with stakeholders
- Sample datasets included (restaurant, mobile app, retail)

## Demo

Open `index.html` in your browser — no server needed.

> **Note:** You need an Anthropic API key to run the AI analysis. See setup below.

## Setup

### 1. Get an API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up or log in
3. Navigate to **API Keys** and create a new key

### 2. Add Your API Key

Open `index.html` and find this section in the `<script>` block:

```js
const resp = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "x-api-key": "YOUR_API_KEY_HERE",   // <-- add your key here
    "anthropic-version": "2023-06-01"
  },
  ...
```

> **Security tip:** Never commit your API key to a public GitHub repo. For production, use a backend server or environment variables.

### 3. Open in Browser

Just open `index.html` — no install or build step needed.

## How to Deploy (GitHub Pages)

1. Push this repo to GitHub
2. Go to your repo **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Your app will be live at `https://yourusername.github.io/customer-survey-analyzer`

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, CSS, JavaScript (vanilla) |
| AI | Anthropic Claude API (`claude-sonnet-4-20250514`) |
| Fonts | DM Sans, DM Mono (Google Fonts) |
| Hosting | GitHub Pages (static) |

## Project Structure

```
customer-survey-analyzer/
├── index.html       # Main app (all-in-one: HTML + CSS + JS)
└── README.md        # This file
```

## About

Built by [Your Name] as part of a CS Business with AI portfolio.

This project demonstrates:
- Real AI/API integration
- Business-focused data analysis
- Frontend development
- JSON parsing and dynamic UI rendering
