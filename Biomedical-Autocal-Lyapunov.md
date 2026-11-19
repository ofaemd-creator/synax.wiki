# 🩺 Biyomedikal Sıfır-Sapmalı Lyapunov Öz-Kalibrasyonu

Yoğun bakım ve ameliyathane ortamlarında kullanılan EKG, İnvaziv Arteriyel Kan Basıncı (IBP) ve pulse oksimetre sensörleri termal kaymalar, hasta hareketi ve kablo esnemesi nedeniyle zemin çizgisi kayması (baseline drift) yaşarlar.

<div align="center">
  <img src="https://raw.githubusercontent.com/ofaemd-creator/synax/main/assets/studio/synax-biomed-autocal.jpg" alt="Biomed Autocal" width="90%" />
</div>

---

## 📐 Matematiksel Model: Daralmalı Lyapunov-Kalman Fonksiyonu

SYNAX, her sensör döngüsünde Lyapunov enerji fonksiyonunun kesin monoton daralmasını garanti eder:

$$V_k = \frac{1}{2} e_k^2 + \frac{1}{2} \theta_k^T P^{-1} \theta_k$$

$$V_{k+1} - V_k < -\alpha \|e_k\|^2 \quad (\alpha > 0)$$

Bu eşitsizlik sağlandığı sürece sensör sapması ($e_k$) asimptotik olarak sıfıra yakınsar. Sistem IEEE-754 standardındaki beklenmedik `NaN` veya `Inf` değerlerini donanımsal `heal(0.0)` komutuyla 0-gecikmeyle onarır.
