# InterviewMe Privacy Policy

Effective date: 2026-07-18

InterviewMe (hereinafter "the App") is a device-first interview preparation tool. This policy explains how the App handles your data.

## The Short Version

Your resume, Q&A cards, and settings **stay on your device**. We do not operate any servers, and we do not collect, transmit, or analyze your data. The AI feature uses your own DeepSeek API key to call DeepSeek directly.

## Data Storage

| Data | Location | Notes |
|---|---|---|
| Resume & Q&A cards | Local app documents directory (JSON) | Never leaves the device unless you export it |
| DeepSeek API Key | iOS Keychain | Never written to files, logs, or resume data |
| Preferences (theme, reading settings) | Local UserDefaults | Never leaves the device |

## Network Requests

The App only sends network requests when you actively use AI features (generate answers, tags, follow-ups, resume normalization). In these cases, relevant resume content and questions are sent to **DeepSeek API** (api.deepseek.com). These requests:

- Use **your own API key**; billing and quotas are governed by your agreement with DeepSeek
- Do not pass through any servers we operate (we have none)
- DeepSeek's handling of request content is governed by its privacy policy: https://api-docs.deepseek.com/

The App makes no other network connections.

## App Store Privacy Labels

- **No data collected by the developer**: no accounts, no ads, no analytics, no tracking.
- Resume text sent to DeepSeek during AI generation is content you actively trigger — it is not collected or linked by this app's developer.

## Export & Sharing

You can proactively export PDF or Markdown and share to other apps via the system share sheet. Exports are entirely user-initiated and written only to the app's temporary directory.

## Deleting Data

Deleting the app removes all local data. The API Key in Keychain can be manually deleted via in-app Settings.

## Contact

For privacy-related questions, contact us through the support channel provided on the App Store page.
