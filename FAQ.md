---

## General

### What is Musicly?

A desktop chord-sheet and tab platform written in Rust. It renders chords over lyrics, transposes live, synthesizes chord audio, autoscrolls, and offers an AI analysis layer.

### Is it free?

Yes. MIT License. See [LICENSE](https://github.com/taurus-software-company/Musicly/blob/main/LICENSE).

### What platforms does it support?

Linux, macOS, and Windows — anything `dioxus` desktop and `rodio` support.

### Do I need an internet connection?

No. Musicly works fully offline. The AI provider falls back to the deterministic `MockAi` when no HTTP config is set.

### Can I import from Ultimate Guitar or other sites?

Not yet. The parser accepts **ChordPro** text, which is a common export format. You can paste ChordPro text into a new song (see [Roadmap](Roadmap) Phase 7 for import features).

---

## AI

### Do I need an API key?

No. The default `MockAi` provider works offline with no key.

### Which AI providers are supported?

Two ship today:

- `MockAi` — deterministic, offline
- `HttpAi` — any OpenAI-compatible chat-completions endpoint

You can add more — implement `MusicAi`. See [AI Providers](AI-Providers).

### How do I enable the HTTP provider?

Set two environment variables:

```env
MUSICLY_AI_ENDPOINT=https://api.openai.com/v1/chat/completions
MUSICLY_AI_API_KEY=sk-...```