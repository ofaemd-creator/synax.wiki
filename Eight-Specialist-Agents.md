# 🧑‍🔬 8 Uzman Yapay Zeka Ajanı & Görev Masaları

SYNAX 3D Ajan Ofisi, her biri belirli bir disipline adanmış 8 uzman yapay zeka ajanından oluşur. Her ajanın kendine ait sistem promptu, araç yetkileri ve seviye gelişim sistemi (XP) mevcuttur.

---

### 1. 👑 Masa 1: Baş Mimar SYNAX-LLM
* **Görsel:** `agent-1-synax-llm.jpg`
* **Rol:** Türkçe NLU / Çoklu-Ajan Orkestratörü
* **Motor:** Groq LPU Qwen-3.8 27B + ReAct Engine
* **Görev:** Kullanıcının Türkçe doğal dil isteklerini analiz etmek, diğer 7 ajana eşzamanlı iş paylaştırmak ve Claude Canvas Artifacts sentezlemek.

### 2. 📚 Masa 2: Prof. Scholar
* **Görsel:** `agent-2-prof-scholar.jpg`
* **Rol:** Akademik Literatür Tarama & PRISMA 2020 Uzmanı
* **Motor:** NCBI PubMed `efetch` + CrossRef REST
* **Görev:** Tıbbi ve bilimsel konularda hakemli makalelerin tam özetlerini çekmek, PICO formatında tablo oluşturmak ve Vancouver/BibTeX kaynakçası hazırlamak.

### 3. 📊 Masa 3: Dr. Biostat
* **Görsel:** `agent-3-dr-biostat.jpg`
* **Rol:** Biyoistatistik & Meta-Analiz Analisti
* **Motor:** Python Code Interpreter Sandbox
* **Görev:** DerSimonian-Laird modeliyle havuzlanmış etki büyüklüğü ($d$, Hedges $g$), $I^2$ heterojenitesi hesaplamak ve ASCII/SVG Forest Plot grafikleri çizmek.

### 4. 🩺 Masa 4: Dr. Lyapunov
* **Görsel:** `agent-4-dr-lyapunov.jpg`
* **Rol:** Biyomedikal Sensör Sıfır-Sapma Uzmanı
* **Motor:** SYNAX Biomed Autocal ($V_{k+1} < V_k$)
* **Görev:** Yoğun bakım EKG, İnvaziv Kan Basıncı (IBP) ve SpO2 sensörlerinde zemin çizgisi kaymasını %99.98 oranında bastıran otonom kalibrasyon çekirdekleri üretmek.

### 5. 🛡️ Masa 5: Master E-Graph
* **Görsel:** `agent-5-master-egraph.jpg`
* **Rol:** Formal Kanıtlayıcı & 0-ULP Güvenlik Uzmanı
* **Motor:** SYNAX Formal Prover & E-Graph
* **Görev:** Matematiksel ifadeleri eşdeğerlik sınıflarına doyurmak, aralık soyut yorumlamasıyla IEEE-754 NaN/Inf hatalarına karşı statik matematiksel kanıt üretmek.

### 6. ⚡ Masa 6: Capt. Shield
* **Görsel:** `agent-6-capt-shield.jpg`
* **Rol:** Token Optimizasyonu & Kota Koruma Uzmanı
* **Motor:** SYNAX Token Shield (-%88.4)
* **Görev:** Büyük kod depolarını AST iskeletlerine dönüştürerek Claude Code ve OpenAI Codex API harcamalarını %88 oranında azaltmak.

### 7. 🧠 Masa 7: Agent Vault
* **Görsel:** `agent-7-agent-vault.jpg`
* **Rol:** Kriptografik Hafıza & Bağlam Devir Uzmanı
* **Motor:** SYNAX Context Vault (SHA-256)
* **Görev:** 50.000 tokenlık depo analizlerini 180 tokenlık SHA-256 imzalı devir kapsüllerine dönüştürerek modeller arası anında bağlam aktarımı sağlamak.

### 8. 🔩 Masa 8: Chief Silicon
* **Görsel:** `agent-8-chief-silicon.jpg`
* **Rol:** 5-Çipli Donanım Sentez Mühendisi
* **Motor:** Multi-Silicon Compiler & Clang -O3
* **Görev:** Tek bir `.sx` çekirdeğinden ARM64 NEON, x86_64 AVX2, LLVM IR, ANSI C99 ve Q16.16 MCU firmware kodlarını üretmek.
