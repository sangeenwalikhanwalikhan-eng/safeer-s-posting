<p align="center">
  <img src="assets/banner.svg" alt="Safeer Posting" width="100%">
</p>

<h1 align="center">Safeer Posting 🇵🇰</h1>

<p align="center"><strong>Pakistan education news → AI-written social media posts, in one dashboard.</strong></p>

<p align="center">
  <a href="https://sangeenwalikhanwalikhan-eng.github.io/safeer-s-posting/"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20Live%20Demo-Open%20the%20app-0f5132?style=for-the-badge" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/HTML-CSS-JS-e34f26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML CSS JS">
  <img src="https://img.shields.io/badge/single%20file-no%20build-blue?style=for-the-badge" alt="Single file, no build step">
</p>

**Safeer Posting** is a single-page web app that pulls the latest education news from Pakistan (exams, boards, jobs, scholarships and admissions), lets you pick the stories you care about, and uses AI to write ready-to-publish posts for Facebook, Instagram and X/Twitter.

---

## ✨ Features

| | Feature |
|---|---|
| 📰 | **Live news feed** — education, exams, board results, jobs, scholarships and admissions from NewsData.io + GNews |
| 🤖 | **AI post writer** — Google Gemini 1.5 Flash, with a Groq fallback, turns a headline into a complete social post |
| 💬 | **AI assistant** — ask about Pakistani education news or get help writing |
| 🎨 | **Post editor** — edit the text, add an image, choose a platform and copy or share |
| 🔗 | **Share links** — opens Facebook, Instagram or X using the accounts you saved |
| ⏱ | **Auto-refresh** — prepares fresh posts every 2 hours |
| 🗂 | **Works offline-ish** — posts stay for 14 days in your browser; no account or database needed |
| 📱 | **Mobile-first design** — built to use on a phone |

## 🚀 Try it

👉 **Live app:** https://sangeenwalikhanwalikhan-eng.github.io/safeer-s-posting/

No install needed — it runs in the browser.

### Run it locally

```bash
git clone https://github.com/sangeenwalikhanwalikhan-eng/safeer-s-posting.git
cd safeer-s-posting
# then simply open index.html in your browser
```

## 🔑 API keys

The app uses free-tier APIs. Open the app → **Settings → API Keys**, paste your keys and tap **Save API Keys**. Keys are stored only in your browser (`localStorage`) and are sent only to the API provider when needed.

| Key | Used for | Where to get it |
|---|---|---|
| Google Gemini | AI posts and chat | [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) |
| Groq | AI fallback | [console.groq.com/keys](https://console.groq.com/keys) |
| NewsData.io | News headlines | [newsdata.io](https://newsdata.io) |
| GNews | News headlines | [gnews.io](https://gnews.io) |
| Pexels | Post images | [pexels.com/api](https://www.pexels.com/api/) |

> The app still opens without keys, but live news and AI features need them.

## 📝 How it works

1. The app fetches Pakistan education news in the background.
2. Pick one or more stories on the **News** page — or tap **Generate Posts for All News Now**.
3. AI writes platform-specific posts for you.
4. Edit the post, add an image, and share it to your saved account.

## 🛠 Tech

- **HTML + CSS + JavaScript** — one file, no framework, no build step
- **Google Gemini / Groq** — AI text generation
- **NewsData.io / GNews** — news sources
- **Pexels** — images
- **localStorage** — posts, accounts and API keys stay on the device
- **GitHub Pages** — hosting

## 🔒 Security note

> **Important:** early versions of this project had API keys written directly in `index.html`. Because the file is public, those keys must be treated as **compromised** and should be revoked. They have been removed from the current version; keys are now entered by the user and kept in the browser only. Old keys may still appear in the git history — revoking them is what makes them safe.

If you fork or reuse this project:

- Never commit API keys, tokens or passwords.
- Revoke any key that has ever been pushed to a public repository.
- For a real production app, put the API keys in a small backend (for example a serverless function) instead of the browser.

## 📄 License

MIT — free to use, learn from and modify. See [LICENSE](LICENSE).
