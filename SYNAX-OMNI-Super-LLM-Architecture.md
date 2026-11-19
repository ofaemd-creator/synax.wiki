# 🧠 SYNAX-OMNI v6.0 Süper-LLM Mimarisi

SYNAX-OMNI v6.0, klasik şablonlu yanıtlardan tamamen arındırılmış, **akıl yürütme (Reasoning) ve araç çağırma (Tool Calling / ReAct)** temelli gerçek bir büyük dil modeli orkestrasyon motorudur.

<div align="center">
  <img src="https://raw.githubusercontent.com/ofaemd-creator/synax/main/assets/studio/synax-llm-foundry.jpg" alt="SYNAX LLM Foundry" width="90%" />
</div>

---

## 1. Dört Aşamalı ReAct Döngüsü

Kullanıcı bir girdi girdiğinde sistem şu adımları işletir:

1. **Alan & Niyet Analizi (`detect_prompt_domain`):**
   * `chat`: Sohbet, selamlaşma veya tanışma ifadelerinde doğrudan akıcı Türkçe yanıt üretir.
   * `medical_academic`: Tıp, klinik, ilaç veya biyomedikal sorularda canlı PubMed `efetch` ve CrossRef aramalarını tetikler.
   * `code_engineering`: Yazılım, algoritma ve matematik sorularında Python Code Interpreter sandbox ortamını hazırlar.
   * `general_knowledge`: Genel dünya bilgisi sorularında Wikipedia TR/EN ve DuckDuckGo verilerini toplar.

2. **Canlı Bilgi ve Literatür Toplama (Tool 1 & Tool 2):**
   * **NCBI PubMed E-Utilities:** Türkçe terimleri `TR_TO_EN_MESH` sözlüğüyle İngilizce MeSH karşılıklarına dönüştürür; `esearch` ve `efetch` ile hakemli tam özetleri çeker.
   * **Wikipedia TR & EN:** Ansiklopedik bilgiyi REST API üzerinden çeker.
   * **CrossRef:** Akademik DOI, dergi adı ve yazar listesini doğrular.

3. **Çok Modelli LLM İnferansı (Groq LPU Cascade):**
   * Varsayılan olarak Groq LPU donanımında çalışan **`qwen/qwen3.8-27b`** (veya `openai/gpt-oss-120b`, `allam-2-7b`) modellerini kullanır.
   * Kullanıcı BYOK modülüyle kendi Anthropic Claude, OpenAI GPT-4o, Google Gemini veya Yerel Ollama modellerini bağlayabilir.

4. **Claude Tarzı Canvas & Artifact Üretimi:**
   * Sorunun niteliğine göre canlı çalıştırılabilir Python kodu, interaktif HTML/JS aracı, klinik karar protokolü veya formal kanıt raporu üretir.
   * Python kodları yerel sandbox içinde otomatik olarak test edilir ve `stdout` sonucu kullanıcıya gösterilir.
