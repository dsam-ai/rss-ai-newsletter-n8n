# RSS AI Newsletter Digest — n8n + Groq

![n8n](https://img.shields.io/badge/n8n-workflow-orange?logo=n8n)
![Groq](https://img.shields.io/badge/Groq-llama--3.3--70b-blue)
![Gmail](https://img.shields.io/badge/Gmail-integrated-red?logo=gmail)
![Schedule](https://img.shields.io/badge/schedule-daily%208am-green)
![License](https://img.shields.io/badge/license-MIT-green)

A fully automated daily newsletter pipeline. Fetches stories from **3 RSS feeds**, summarizes the best content using **Groq AI (llama-3.3-70b-versatile)**, and emails a beautiful HTML digest — every morning at 8am, zero manual effort.

---

## Use Case

Ideal for:
- **Content creators** who want a daily briefing on their niche
- **Marketing teams** running curated newsletters for clients
- **Agencies** delivering branded newsletters as a service
- **Researchers** monitoring specific topic feeds daily

---

## Architecture

```
Schedule Trigger (Daily 8:00 AM)
         │
         ├──► RSS Feed: TechCrunch ──┐
         ├──► RSS Feed: Wired       ─┤──► Merge All Feeds
         └──► RSS Feed: NYT Tech   ──┘
                                       │
                                       ▼
                               Prepare Stories Text
                               (Code node: top 9 items)
                                       │
                                       ▼
                          Groq AI Summarize
                          (llama-3.3-70b-versatile)
                                       │
                                       ▼
                              Build HTML Email
                              (Code node: styled template)
                                       │
                                       ▼
                             Gmail Send Digest
                             (to subscriber list)
```

---

## Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Schedule: Daily 8am | `n8n-nodes-base.scheduleTrigger` | Fires at 08:00 every day |
| 2 | RSS Feed: TechCrunch | `n8n-nodes-base.rssFeedRead` | Fetches TechCrunch stories |
| 3 | RSS Feed: Wired | `n8n-nodes-base.rssFeedRead` | Fetches Wired stories |
| 4 | RSS Feed: NYT Tech | `n8n-nodes-base.rssFeedRead` | Fetches NYT Tech stories |
| 5 | Merge All Feeds | `n8n-nodes-base.merge` | Combines all feed items |
| 6 | Prepare Stories Text | `n8n-nodes-base.code` | Selects top 9, formats for LLM |
| 7 | Groq AI Summarize | `n8n-nodes-base.httpRequest` | Generates newsletter content |
| 8 | Build HTML Email | `n8n-nodes-base.code` | Wraps content in HTML template |
| 9 | Gmail Send Digest | `n8n-nodes-base.gmail` | Delivers the email |

---

## Setup Guide

### 1. Prerequisites
- [n8n](https://n8n.io) instance (cloud or self-hosted)
- Gmail account with OAuth2 configured
- Groq API key → [console.groq.com](https://console.groq.com)

### 2. Configure Credentials

#### Gmail OAuth2
1. Enable **Gmail API** in [Google Cloud Console](https://console.cloud.google.com)
2. Create OAuth 2.0 credentials (Web application type)
3. Redirect URI: `https://your-n8n-domain/rest/oauth2-credential/callback`
4. In n8n → Settings → Credentials → **Gmail OAuth2** → add your credentials

#### Groq API Key
1. Go to [console.groq.com/keys](https://console.groq.com/keys) → Create API Key
2. In n8n → Settings → Credentials → New → **HTTP Header Auth**
   - Header Name: `Authorization`
   - Header Value: `Bearer gsk_YOUR_GROQ_API_KEY`

### 3. Customize RSS Feeds
Replace the RSS URLs in nodes 2, 3, and 4 with feeds relevant to your niche:

```
Tech:     https://feeds.feedburner.com/TechCrunch
AI:       https://www.artificialintelligence-news.com/feed/
Business: https://feeds.hbr.org/harvardbusiness
Finance:  https://feeds.content.dowjones.io/public/rss/mw_realtimeheadlines
SaaS:     https://saastr.com/feed/
```

### 4. Set Subscriber Email
In the **Gmail Send Digest** node, update the `sendTo` field:
- Single address: `subscriber@example.com`
- Multiple: use a Gmail Group or a distribution list

### 5. Adjust Schedule
In **Schedule: Daily 8am**, change the cron expression:
- `0 8 * * *` — every day at 8am
- `0 8 * * 1-5` — weekdays only
- `0 8 * * 1` — weekly on Mondays

### 6. Import & Activate
1. n8n → Workflows → Import from File → `workflow.json`
2. Map credentials to each node
3. Click **Activate**

---

## Customization Tips

### Change the AI tone
In the **Groq AI Summarize** node, edit the system prompt:
- Add your newsletter name and brand voice
- Specify the target audience
- Request specific sections (e.g., "always include a 'Key Takeaway for Founders' section")

### Email template
The **Build HTML Email** node generates the wrapper HTML. Edit the gradient colors, fonts, and footer to match your brand.

---

## Example Output

```html
<h2>🔥 Today's Top Stories</h2>

<h3>OpenAI Launches New Model</h3>
<p><strong>Takeaway:</strong> GPT-5 sets new reasoning benchmarks...</p>
<a href="https://techcrunch.com/...">Read more →</a>

<h3>Editor's Take</h3>
<p>The biggest trend today is the acceleration of AI integration...</p>
```

---

## Author

Built by **Dilovar Sam** — AI Automation Freelancer  
n8n cloud: [dsam.app.n8n.cloud](https://dsam.app.n8n.cloud)

---

## License

MIT
