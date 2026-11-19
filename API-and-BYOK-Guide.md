# 🔑 API Gateway & Kendi Modelini Bağlama (BYOK) Rehberi

SYNAX-OMNI v6.0, kullanıcılara kendi yapay zeka hesaplarını bağlama (Bring Your Own Key) özgürlüğü sunar.

---

## 🌐 Desteklenen Sağlayıcılar
* **Groq LPU:** Ultra-hızlı inferans (`gsk_...` anahtarı ile `qwen/qwen3.8-27b` veya `openai/gpt-oss-120b`).
* **Anthropic Claude Code:** `sk-ant-...` anahtarı ile Claude 3.7 Sonnet / Opus.
* **OpenAI Codex:** `sk-...` anahtarı ile GPT-4o / GPT-4o-mini.
* **Google Gemini:** `AIza...` anahtarı ile Gemini 2.5 Flash / Pro.
* **OpenRouter:** `sk-or-...` anahtarı ile ücretsiz ve açık kaynak modeller.
* **Yerel Ollama:** `http://127.0.0.1:11434` üzerinden tamamen çevrimdışı ve ücretsiz inferans.

---

## 🔒 Güvenlik Mimarisi
* Kullanıcı API anahtarları asla GitHub veya üçüncü taraf sunuculara gönderilmez.
* Tarayıcıda `localStorage` üzerinde veya yerel makinede `~/.synax/user_accounts.json` dosyasında `chmod 600` yetkisiyle saklanır.
