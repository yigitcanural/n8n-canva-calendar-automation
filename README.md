# 📅 Nail Salon Müsaitlik Otomasyonu — n8n + Google Calendar + Canva API

Bir güzellik salonu için geliştirdiğim, randevu takviminden müsait saatleri otomatik olarak hesaplayıp **Canva API** ile görsel tasarıma dönüştüren otomasyon sistemidir. Oluşturulan görseller Instagram story, DM veya WhatsApp üzerinden paylaşılabilir.

Müşterimin isteği doğrultusunda iPhone'da **Shortcuts** uygulamasından ana ekrana günlük, yarınki ve haftalık müsaitliği gösteren butonlar oluşturdum. Bu butonlara basıldığında müsaitlik görselleri otomatik tasarlanıp telefona kaydedilir. İstek doğrultusunda aynı sistem Android telefonlara APK ve widget olarak da kurulabilir.

> **Amaç:** Müşteri "müsait saatiniz var mı?" diye sorduğunda, tek tıkla güncel müsaitlik görseli oluşturmak — manuel kontrol ve tasarım sürecini tamamen otomatikleştirmek.

---

## ✨ Özellikler

- 📆 **Google Calendar** entegrasyonu — Randevular otomatik çekilir
- 🧠 **Akıllı slot hesaplama** — 2 saatlik periyotlarla müsait aralıklar bulunur
- 🎨 **Canva API** ile otomatik görsel oluşturma — Hazır template'e veri doldurulur
- 🌐 **Webhook tabanlı** — Tek bir HTTP isteğiyle çalışır
- 📱 **Instagram, WhatsApp, DM** ile paylaşıma uygun çıktı

---

## 🔧 Nasıl Çalışır?

```
Webhook isteği → Google Calendar'dan randevuları çek → Boş slotları hesapla → Canva'da görsel oluştur → Görsel linkini döndür
```

### Webhook Endpointleri

| Endpoint | İşlev |
|----------|-------|
| `/bosluk-sorgula` | Bugünkü müsait saatler → Canva görseli |
| `/yarin-sorgula` | Yarınki müsait saatler → Canva görseli |
| `/haftalik-sorgula` | Haftalık müsaitlik tablosu → Canva görseli |

---

## 🧩 Kullanılan Teknolojiler

| Teknoloji | Kullanım |
|-----------|----------|
| n8n | Workflow otomasyon platformu |
| Google Calendar API | Randevu verilerini çekme |
| Canva API | Otomatik görsel oluşturma |
| JavaScript | Müsaitlik hesaplama algoritması |
| Webhook | Tetikleme ve API entegrasyonu |

---

## ⚙️ Müsaitlik Algoritması

- Çalışma saatleri: **11:00 - 22:00**
- Slot süresi: **2 saat**
- Varsayılan slotlar: `11-13`, `13-15`, `15-17`, `18-20`, `20-22`
- Randevu varsa → O slot otomatik çıkarılır
- Kaymış düzende → En uygun kombinasyon hesaplanır
- Geçmiş saatler otomatik filtrelenir

---

## 🚀 Kurulum

1. [n8n](https://n8n.io) hesabı oluşturun (cloud veya self-hosted)
2. **Workflow → Import from File** ile JSON dosyasını yükleyin
3. JSON dosyasındaki aşağıdaki alanları kendi bilgilerinizle değiştirin:

| Placeholder | Açıklama |
|-------------|----------|
| `YOUR_EMAIL@gmail.com` | Google Calendar'a bağlı e-posta adresiniz |
| `YOUR_GOOGLE_CALENDAR_CREDENTIAL_ID` | n8n'de tanımladığınız Google Calendar credential ID'si |
| `YOUR_CANVA_OAUTH2_CREDENTIAL_ID` | n8n'de tanımladığınız Canva OAuth2 credential ID'si |
| `YOUR_CANVA_TEMPLATE_ID_DAILY` | Canva'da oluşturduğunuz günlük müsaitlik template ID'si |
| `YOUR_CANVA_TEMPLATE_ID_TOMORROW` | Canva'da oluşturduğunuz yarınki müsaitlik template ID'si |
| `YOUR_CANVA_TEMPLATE_ID_WEEKLY` | Canva'da oluşturduğunuz haftalık müsaitlik template ID'si |

4. Canva'da müsaitlik template'lerini oluşturun
5. Webhook URL'lerini kullanmaya başlayın
6. iPhone'da **Shortcuts** uygulamasından her webhook URL'si için birer kısayol oluşturun (Günlük, Yarın, Haftalık) ve ana ekrana ekleyin. Butona basıldığında webhook tetiklenir, görsel otomatik oluşturulur ve telefona kaydedilir. Android kullanıcıları için aynı mantıkla APK ve ana ekran widget'ı olarak da yapılandırılabilir.

---

## 📸 Örnek Çıktı

<div align="left">
<img width="250" alt="Günlük Müsaitlik" src="https://github.com/user-attachments/assets/de7876a4-10c7-44d1-afd6-e330b0b1f2e1" />
</div>

---

<div align="left">
<img width="250" alt="Yarınki Müsaitlik" src="https://github.com/user-attachments/assets/8f103dd5-0919-476c-ba29-6b795ab2810b" />
</div>

---

<div align="left">
<img width="250" alt="Haftalık Müsaitlik" src="https://github.com/user-attachments/assets/3d97589f-882f-4da8-8fca-ce32365eae88" />
</div>

---

## 👤 Hakkımda

Bu otomasyon, bir güzellik salonunun günlük müsaitlik paylaşımını kolaylaştırmak amacıyla geliştirilmiştir. Diğer projelerim için [GitHub profilime](https://github.com/yigitcanural) göz atabilirsiniz.
