<h1 align="center">Kerem Sert</h1>

<p align="center">
  <b>Bilişim Sistemleri Mühendisliği Öğrencisi · Backend Geliştirme ve Uygulamalı Yapay Zekâ</b><br>
  Piri Reis Üniversitesi · İstanbul, Türkiye
</p>

<p align="center">
  <a href="https://keremsert.com.tr"><img src="https://img.shields.io/badge/Portfolyo-keremsert.com.tr-181717?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolyo"></a>
  <a href="https://linkedin.com/in/keremsert"><img src="https://img.shields.io/badge/LinkedIn-Kerem%20Sert-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:keremsert54@gmail.com"><img src="https://img.shields.io/badge/E--posta-%C4%B0leti%C5%9Fim-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-posta"></a>
</p>

<p align="center">
  <a href="README.md">🇬🇧 English</a> | 🇹🇷 <b>Türkçe</b>
</p>

---

## 👋 Hakkımda

Piri Reis Üniversitesi Bilişim Sistemleri Mühendisliği bölümünde 3. sınıf öğrencisiyim. Eğitimim tamamen İngilizce ve tam burslu; Ocak 2028'de mezun olmayı planlıyorum.

**Backend mühendisliği** ve **uygulamalı yapay zekâ** üzerine çalışıyorum. Güvenilir servisler yazmayı, bunları düzgün biçimde test etmeyi ve açıklanabilir, doğrulanabilir ML / LLM sistemleri kurmayı önemsiyorum.

Çalışırken şu üç ilkeyi benimsiyorum:

- **Test edilmiş, tekrarlanabilir kod:** TDD, CI/CD ve ölçülebilir test kapsamı
- **Güvenilir makine öğrenmesi:** Veri sızıntısına izin vermeyen değerlendirme, SHAP ile açıklanabilirlik ve şişirilmemiş metrikler
- **Pragmatik yapay zekâ mühendisliği:** Her probleme LLM çözüm değildir; önemli olan doğru aracı seçmek

🎯 **Yeni fırsatlara açığım:** yazılım mühendisliği stajları · junior backend / yapay zekâ mühendisliği pozisyonları · yapay zekâ, veri bilimi veya yazılım mühendisliği alanında yüksek lisans

---

## 🏗️ Deneyim

### Yazılım Mühendisliği Stajyeri · Tekfen Holding
*Ağustos 2026 – Eylül 2026 · İstanbul (ofiste)*

Mühendislik çizimleri (P&ID) hakkında doğal dille soru sorulabilen, şirket içi sunucularda çalışan bir yapay zekâ asistanı projesinde görev aldım. Proje, bilgisayarlı görü ile LLM'leri bir araya getiriyordu.

- **LibreChat** arayüzüne bağlı **FastAPI ve Docker** tabanlı backend servisleri geliştirdim
- Büyük çizimlerde dilimli çıkarım (sliced inference) kullanan bir **RT-DETR** sembol dedektörü eğittim. YOLOv8'in AGPL-3.0 lisansı kapalı kaynaklı kullanıma uygun olmadığı için yaptığım **lisans incelemesi** sonucunda RT-DETR'yi tercih ettim
- **OpenCV** ile boru topolojisini çıkarıp çizimi bir graf olarak modelledim
- LLM'in çok adımlı bağlantıları kaçırdığını fark edince bağlantı sorgularını **deterministik graf gezintisine** taşıdım; LLM'i yalnızca sonuçları açıklamak için kullandım
- KVKK ve GDPR'a uygun LLM kullanımı için **Presidio ile kişisel veri maskeleyen (Türkçe NER dahil) bir LiteLLM proxy** kurdum

> **Kullandığım teknolojiler:** Python · FastAPI · Docker · RT-DETR · OpenCV · LiteLLM · Ollama · Qwen3-VL · LibreChat · Presidio

---

## 🚀 Öne Çıkan Projeler

| Proje | Kısaca | Öne çıkanlar |
|---|---|---|
| 🌍 **[SeismoPy](https://github.com/keremsert54/SeismoPy)** | Türkiye sismik verisi için açık kaynaklı (MIT) ML pipeline'ı | AFAD REST API'sinden veri çekme · veri sızıntısını önleyen **zaman bazlı train/test ayrımı** · Ridge, Random Forest ve Gradient Boosting modelleri · **SHAP** ile açıklanabilirlik · Gutenberg-Richter ve Omori analizi · GitHub Actions ile CI/CD ve **%100 test kapsamı** |
| 🌐 **[EduConnect](https://educonnect.tr)** | Canlıda çalışan öğrenci iş birliği platformu | React · Node.js · PostgreSQL · **Socket.IO** ile gerçek zamanlı mesajlaşma · **JWT** ile kimlik doğrulama · çalışma grupları ve kaynak paylaşımı |
| 🧪 **[E-Ticaret Sepet Testleri](https://github.com/keremsert54/eticaret-pytest)** | Backend test otomasyon altyapısı | FastAPI · SQLAlchemy · Pytest · birim ve entegrasyon testleri · **sınır değer analizi** · fixture ile veritabanı izolasyonu · **%91 test kapsamı** |
| 💻 **[Portfolyo](https://keremsert.com.tr)** | Kişisel web sitem | Next.js 15 · TypeScript · Tailwind · Framer Motion · Türkçe/İngilizce dil desteği · açık/koyu tema · EmailJS ile iletişim formu |

<details>
<summary><b>Diğer projeler</b></summary>

<br>

- 💧 **[FitTrack](https://github.com/keremsert54/FitTrack):** Android fitness uygulaması (Java, Firebase Realtime Database ve Auth, çoklu dil desteği)
- 📱 **[Course Portal](https://github.com/keremsert54/keremsert-courseportal):** Android ders kayıt uygulaması (Kotlin, Firebase Auth, Firestore)
- ✈️ **[Trip Mate](https://github.com/keremsert54/keremsert-tripmate):** Çok günlük seyahat planlayıcı (React)
- 💼 **[Django Portfolyo](https://github.com/keremsert54/keremsert-website):** Docker ile paketlenmiş Django sitesi (İleri Web Programlama dersi)

</details>

---

## 🛠️ Teknolojiler

**Diller**<br>
<img src="https://skillicons.dev/icons?i=py,js,ts,java,kotlin,html,css" alt="Diller">

**Backend ve Frontend**<br>
<img src="https://skillicons.dev/icons?i=fastapi,nodejs,django,react,nextjs,tailwind" alt="Backend ve Frontend">

**Veri, DevOps ve Test**<br>
<img src="https://skillicons.dev/icons?i=postgres,firebase,docker,git,github,githubactions,pytest" alt="Veri, DevOps ve Test">

**Yapay Zekâ ve ML**<br>
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/SHAP-8A2BE2?style=flat-square" alt="SHAP">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/RT--DETR-FF6F00?style=flat-square" alt="RT-DETR">
<img src="https://img.shields.io/badge/LiteLLM-1C3C3C?style=flat-square" alt="LiteLLM">
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square" alt="Ollama">
<img src="https://img.shields.io/badge/LibreChat-00A67D?style=flat-square" alt="LibreChat">
<img src="https://img.shields.io/badge/Presidio-0078D4?style=flat-square" alt="Presidio">

---

## 🎓 Eğitim ve Sertifikalar

**Lisans: Bilişim Sistemleri Mühendisliği**, Piri Reis Üniversitesi (2023 – Ocak 2028, tahmini)
%100 İngilizce program · Tam burslu

<details>
<summary><b>Sertifikalar</b></summary>

<br>

- AWS Academy Graduate: Cloud Foundations (AWS, 2026)
- Introduction to Cybersecurity (Cisco, 2026)
- English for IT 1 (Cisco, 2026)
- JavaScript Essentials 1 ve 2 (Cisco, 2025–2026)
- Hands-On React Native Training (Udemy, 2026)
- Modern Web Development with Next.js (Udemy, 2025)
- React JS: Practical React JS & Redux Training (Udemy, 2025)
- Introduction to Programming with Java (Udemy, 2025)
- Web Development & Server Deployment (Udemy, 2025)
- Python Programlama Dili (BTK Akademi, 2024)

</details>

---

## 📫 İletişim

Backend mühendisliği, uygulamalı yapay zekâ ve araştırma fırsatları üzerine konuşmaktan keyif alırım.

📧 [keremsert54@gmail.com](mailto:keremsert54@gmail.com) · 💼 [LinkedIn](https://linkedin.com/in/keremsert) · 🌐 [keremsert.com.tr](https://keremsert.com.tr)

<p align="center">
  <i>Her gün üretiyor, öğreniyor ve gelişiyorum.</i>
</p>
