<div align="center">

<img src="https://raw.githubusercontent.com/ofaemd-creator/synax/main/assets/studio/synax-master-logo.jpg" alt="SYNAX Master Logo v6.0" width="160" style="border-radius: 26px;" />

# 🚀 SYNAX-OMNI v6.0 Dokümantasyon & Teknik Wiki
### **Kapsamlı Yapay Zeka Aracı, Süper-LLM, 3D Pixar-Tycoon Ajan Ofisi & Formal Biyomedikal Derleyici Ekosistemi**
**Geliştirici & Baş Mimar:** Dr. Ömer Faruk Aydın (`@ofaemd-creator`)

[![Web Platform](https://img.shields.io/badge/Canlı_Platform-synaxcode.com-f59e0b?style=for-the-badge)](https://synaxcode.com)
[![Akademik Portal](https://img.shields.io/badge/Akademik_Portal-synaxcode.org-10b981?style=for-the-badge)](https://synaxcode.org)
[![Masaüstü Uygulaması](https://img.shields.io/badge/Masaüstü-SYNAX_Studio.app-a855f7?style=for-the-badge)](https://github.com/ofaemd-creator/synax-agent-office/releases/latest)

</div>

---

## 🌟 SYNAX Nedir?

**SYNAX**, Dr. Ömer Faruk Aydın tarafından geliştirilen çok boyutlu, egemen bir yapay zeka ve mühendislik platformudur. Proje 4 ana ayaktan oluşur:

1. **SYNAX-OMNI v6.0 Süper-LLM:** Her türlü genel, klinik, yazılımsal ve matematiksel soruyu anlayan; **NCBI PubMed `efetch` tam makale özetleri**, **Wikipedia TR/EN**, **CrossRef DOI** ve **DuckDuckGo** ile anlık gerçek bilgi toplayan, **Python Code Interpreter sandbox** çalıştıran ve **Claude Canvas Artifacts** üreten otonom ReAct motoru.
2. **3D Pixar-Tycoon Ajan Ofisi:** 60 FPS WebGL/Canvas izometrik sahnede çalışan 8 uzman karakter (**SYNAX-LLM, Prof. Scholar, Dr. Biostat, Dr. Lyapunov, Master E-Graph, Capt. Shield, Agent Vault, Chief Silicon**).
3. **SYNAX (.sx) Derleyicisi:** Otonom biyomedikal cihazlarda sıfır-sapmalı (`V_{k+1} < V_k`) öz-kalibrasyon sağlayan, E-Graph eşitlik doygunluğu ve IEEE-754 0-ULP formal aralık kanıtlaması yapan 5-hedefli (ARM64 NEON, AVX2, LLVM IR, C99, Q16.16 MCU) donanım derleyicisi.
4. **Çoklu Platform Entegrasyonu:** Web (`synaxcode.com`), macOS Bağımsız Masaüstü Uygulaması (`SYNAX Studio.app`), VS Code/Cursor/Windsurf/Antigravity eklentisi (`.vsix`) ve Telegram Ajan Botu (`@synax_compiler_bot`).

---

<div align="center">
  <img src="https://raw.githubusercontent.com/ofaemd-creator/synax/main/assets/studio/synax-pixar-tycoon-office.jpg" alt="SYNAX 3D Pixar-Tycoon Office" width="100%" />
</div>

---

## 📑 Wiki Bölümleri & Hızlı Erişim

| Bölüm | Konu | İlgili Sayfa |
|---|---|---|
| **1. Süper-LLM & ReAct** | Groq LPU (Qwen-3.8 27B / GPT-OSS 120B), Canlı RAG ve Claude Canvas | [[SYNAX-OMNI-Super-LLM-Architecture]] |
| **2. 3D Pixar Ofisi** | İzometrik motor, 60 FPS kamera takibi, XP/küre ekonomisi | [[Pixar-Tycoon-3D-Agent-Office]] |
| **3. 8 Uzman Ajan** | Karakter profilleri, görev matrisi, prompt şablonları | [[Eight-Specialist-Agents]] |
| **4. SYNAX (.sx) Dili** | Gramer, tensör tipleri, `safety` blokları ve `intent` yapısı | [[Language-Reference-v1.0]] |
| **5. E-Graph & 0-ULP** | Cebirsel doygunluk, aralık analizi, IEEE-754 bağışıklık | [[E-Graph-and-Formal-Prover]] |
| **6. 5-Çipli Donanım** | ARM64 NEON, AVX2, LLVM IR, C99, Q16.16 MCU sentezi | [[Multi-Silicon-Synthesis]] |
| **7. Biyomedikal Lyapunov** | EKG, IBP, SpO2 sıfır-sapma öz-kalibrasyon teorisi | [[Biomedical-Autocal-Lyapunov]] |
| **8. PRISMA & Meta-Analiz** | PubMed entegrasyonu, Hedges g, Forest Plot, PICO | [[Academic-PRISMA-MetaAnalysis]] |
| **9. Token Shield & Vault** | -%88.4 token sıkıştırma, <180 token SHA-256 kapsülü | [[Token-Shield-Context-Vault]] |
| **10. Kurulum & IDE** | Masaüstü app, VS Code eklentisi, terminal ajanları | [[IDE-Extensions-and-Apps]] |
| **11. API & BYOK** | Kendi API anahtarını bağlama, `api.php` mimarisi | [[API-and-BYOK-Guide]] |

---

## ⚡ Hızlı Kurulum

```bash
# macOS & Linux Masaüstü Uygulaması + 8 Ajan Kurulumu:
curl -fsSL https://raw.githubusercontent.com/ofaemd-creator/synax-agent-office/main/install-desktop.sh | bash

# Windows PowerShell Kurulumu:
irm https://raw.githubusercontent.com/ofaemd-creator/synax-agent-office/main/install-desktop.ps1 | iex
```
