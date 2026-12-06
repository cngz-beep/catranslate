<div align="center">
  <img src="assets/cover.png" width="100%" alt="CATranslate — Different languages. One conversation.">
  <p><strong>Meaning-first multilingual AI for everyday Telegram conversations.</strong></p>
  <a href="https://catranslate.com/">Official website</a> · <a href="https://t.me/YapayZurnaBot">Open in Telegram</a> · <a href="https://catranslate.com/about.html">About the project</a>
  <p><img alt="Status: Live product" src="https://img.shields.io/badge/status-live%20product-5C7855?style=flat-square"> <img alt="Platform: Telegram" src="https://img.shields.io/badge/platform-Telegram-6C508B?style=flat-square"> <img alt="Source: Private" src="https://img.shields.io/badge/source-private-514B59?style=flat-square"></p>
</div>

## A little bot. A world of connection.

CATranslate is an independently developed AI-powered Telegram companion that helps people communicate across languages without leaving the conversation. It is designed around the meaning, tone and structure of a message, rather than word-for-word substitution.

The project brings natural translation, voice notes, image understanding and contextual research into a single conversational experience.

## Product capabilities

<img src="assets/capabilities.png" width="100%" alt="Four product capabilities: text, voice, research and visuals">

| Capability | What it does |
| --- | --- |
| Natural translation | Single-target translation or bilingual replies, configurable target languages and meaning-first output. |
| Voice | Transcribes voice messages and translates their content. |
| Research | Questions about a quoted message via the `/?` reply command. |
| Visuals | Image understanding, text translation from images and image generation using `/p`. |
| Language learning | Facts and quizzes, currently focused on Turkish and Polish. |

## The product in action

<a href="https://catranslate.com/"><img src="assets/website-preview.jpg" width="100%" alt="Screenshot of the official CATranslate landing page"></a>

*Public website screenshot; the conversation displayed on the landing page is illustrative. The real product is accessible in [Telegram](https://t.me/YapayZurnaBot).*

### Early community

| Groups | People | Website languages |
| :---: | :---: | :---: |
| 15 | 33 | 11 |

Figures are a snapshot of the public website on December 6, 2026; they are not audited active-user or revenue metrics. Website localization count is not a claim about the number of translation language pairs.

## Engineering approach

<img src="assets/translation-flow.png" width="100%" alt="Conceptual flow: message, meaning, quality review, translation">

CATranslate describes a dedicated translation orchestration layer that:

- focuses on the current message, preserving its meaning and structure;
- reviews each target-language output;
- repairs or retries output when needed;
- keeps quoted-message research separate from translation context.

The public product documentation describes Gemini-powered speech transcription, visual understanding and research. This diagram is a conceptual product overview, not a disclosure of the private implementation.

## What's next

| Direction | Status |
| --- | --- |
| Personal preferences and additional language pairs | Roadmap |
| Claude-assisted translation quality review | Planned, not live |
| Evaluate xAI/Grok for multilingual translation benchmarks, tone preservation, workflow experiments and developer reliability testing | Proposed evaluation; not a current integration or partnership |

### Why evaluate new AI models?

Multilingual conversational systems need reliable handling of ambiguity, informal expressions and context. A useful next experiment is to compare models on a curated multilingual test set, measure language and tone fidelity, and assess latency and cost before considering production integration. Developer API support would enable systematic testing and iteration without exposing proprietary implementation details.

## About the developer

Built by **Cengiz Savcı**, an independent software developer with interests in software automation, AI-powered products, and IT/network operations.

- [CATranslate](https://catranslate.com/) — product website
- [Telegram bot](https://t.me/YapayZurnaBot) — access the product
- [Project background](https://catranslate.com/about.html) — founder and project information
- [GitHub profile](https://github.com/cngz-beep) — developer portfolio

## Repository scope

This is a **public product showcase**, not an open-source release. It contains original portfolio graphics and public product information only. The application source code, prompts, internal infrastructure, credentials and user data are not included. All rights to the underlying product and private implementation remain reserved.

**Copyright © 2026 Cengiz Savcı — CATranslate.** All rights reserved. This repository is for product demonstration and portfolio purposes only. No open-source license is granted. Public repository content remains subject to GitHub’s Terms of Service and applicable law.
