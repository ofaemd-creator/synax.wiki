# 📚 Akademik PRISMA 2020 & Meta-Analiz Motoru

SYNAX-OMNI v6.0, kanıta dayalı tıp ve sistematik derleme standartlarını (PRISMA 2020) tam otonom bir akış olarak uygular.

<div align="center">
  <img src="https://raw.githubusercontent.com/ofaemd-creator/synax/main/assets/studio/synax-academic-skills-pack.jpg" alt="Academic PRISMA" width="90%" />
</div>

---

## 🔬 Akış Aşamaları

1. **NCBI PubMed E-Utilities:**
   * `esearch.fcgi` ile MeSH indeksli tıp literatürü taranır.
   * `efetch.fcgi` XML ayrıştırıcısı ile çalışma başlığı, dergi adı, yayın yılı ve tam yapılandırılmış özetler (AbstractText) anında çekilir.
2. **PICO Çerçevesi:**
   * Population (Popülasyon), Intervention (Müdahale), Comparison (Karşılaştırma), Outcome (Sonuç) bileşenleri otomatik tablolara dökülür.
3. **DerSimonian-Laird Rastgele Etkiler Meta-Analizi:**
   * Python motoru çalışmaların etki büyüklüklerini ($d$, Hedges $g$) ve %95 güven aralıklarını hesaplar.
   * $I^2$ heterojenite katsayısını belirler ve metin içi atıfları `[1]`, `[2]`, `[3]` şeklinde formatlar.
