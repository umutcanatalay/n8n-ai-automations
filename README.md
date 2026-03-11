# N8N Otomasyon Projeleri

<p align="left">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/License-Personal-green?style=for-the-badge" />
</p>

N8N ile geliştirilen AI destekli otomasyon workflow'larının koleksiyonu. Her workflow `.json` dosyası olarak sunulmakta olup n8n paneline import edilerek kullanılabilir.

---

## 📋 Workflow Listesi

| # | Workflow | Tetikleyici | Entegrasyonlar | Açıklama |
|---|----------|-------------|----------------|----------|
| 1 | [Telegram Search Botu](#1-telegram-search-botu) | Telegram mesajı | Telegram · OpenAI · Serper | Sesli ve yazılı mesajlara AI ile yanıt verir |
| 2 | [Gmail Otomasyonu](#2-gmail-otomasyonu) | Gelen e-posta | Gmail · OpenAI | E-postaları sınıflandırır ve otomatik yanıt verir |
| 3 | [Google Maps Otomasyonu](#3-google-maps-otomasyonu) | Chat | OpenAI · Maps API | Konuma göre işletme bilgisi toplar |
| 4 | [LinkedIn AI Post Üretici](#4-linkedin-ai-post-üretici) | Zamanlayıcı (09:00) | OpenAI · LinkedIn API | Her sabah otomatik LinkedIn gönderisi yazar |
| 5 | [YouTube Video Özetleyici](#5-youtube-video-özetleyici) | Telegram mesajı | Telegram · YouTube API · OpenAI | YouTube linkini özetler ve Telegram'a gönderir |
| 6 | [Haber Takip ve Özet](#6-haber-takip-ve-özet) | Zamanlayıcı (08:00) | RSS · OpenAI · Gmail | Günlük teknoloji haberi bültenini e-postayla gönderir |
| 7 | [GitHub Issue Telegram Bildirici](#7-github-issue-telegram-bildirici) | GitHub event | GitHub · Telegram | Issue ve PR açılınca Telegram bildirimi gönderir |
| 8 | [Instagram DM AI Botu](#8-instagram-dm-ai-botu) | Webhook | Instagram Graph API · OpenAI | Gelen DM'lere AI ile otomatik yanıt verir |

---

## 🚀 Kurulum

### Gereksinimler
- [n8n](https://n8n.io) kurulu olmalı (self-hosted veya cloud)
- OpenAI API anahtarı
- İlgili servis credential'ları (Telegram, Gmail, vb.)

### Import Adımları

1. İstediğin `.json` dosyasını bu repodan indir
2. n8n panelini aç
3. Sol menüden **Workflows** → sağ üst **+** butonuna tıkla
4. **Import from file** seçeneğini seç
5. İndirdiğin `.json` dosyasını yükle
6. `YOUR_*_CREDENTIAL_ID` yazan alanları kendi credential'larınla değiştir
7. Workflow'u **Activate** et

---

## 📌 Workflow Detayları

### 1. Telegram Search Botu

Telegram üzerinden gelen yazılı ve sesli mesajları işleyerek AI Agent ile yanıt veren akıllı bot.

**Özellikler:**
- Sesli mesajları Whisper ile metne çevirir
- GPT-4.1 Mini tabanlı AI Agent
- Serper API ile web araması yapar
- Sohbet geçmişini hafızada tutar

**Gerekli Credential'lar:** `Telegram API` · `OpenAI API` · `Serper API Key`

---

### 2. Gmail Otomasyonu

Gelen e-postaları AI ile analiz eden, kategorilere ayıran ve otomatik yanıt oluşturan otomasyon.

**Özellikler:**
- Gelen mail tetikleyici
- AI ile konu sınıflandırması
- Bilgi çıkarımı (isim, şirket, talep)
- Otomatik yanıt taslağı oluşturur

**Gerekli Credential'lar:** `Gmail OAuth2` · `OpenAI API`

---

### 3. Google Maps Otomasyonu

Konuşma arayüzü üzerinden Google Maps verilerini sorgulayan AI agent.

**Özellikler:**
- Chat arayüzü ile doğal dil sorguları
- Google Maps API entegrasyonu
- İşletme adı, adres ve koordinat çıkarımı

**Gerekli Credential'lar:** `OpenAI API` · `Google Maps API Key`

---

### 4. LinkedIn AI Post Üretici

Her hafta içi sabah 09:00'da belirtilen konuda profesyonel LinkedIn gönderisi yazıp paylaşan otomasyon.

**Özellikler:**
- Haftalık cron zamanlayıcı
- GPT-4o Mini ile içerik üretimi
- LinkedIn UGC API ile doğrudan paylaşım
- Emoji ve hashtag otomatik ekleme

**Gerekli Credential'lar:** `OpenAI API` · `LinkedIn Access Token`

> ⚙️ `Konu Belirle` node'undaki `topic` değişkenini değiştirerek yazılacak konuyu belirleyin.

---

### 5. YouTube Video Özetleyici

Telegram'a gönderilen YouTube linkini analiz edip Türkçe özet çıkaran bot.

**Özellikler:**
- YouTube URL'sinden video ID ayıklama
- YouTube Data API ile video bilgisi çekme
- GPT-4o Mini ile Türkçe özet
- Başlık, önemli noktalar ve çıkarım formatı

**Gerekli Credential'lar:** `Telegram API` · `OpenAI API` · `YouTube Data API Key`

---

### 6. Haber Takip ve Özet

Her sabah 3 farklı RSS kaynağından teknoloji haberlerini çeken, filtreleyen ve özetleyen bülten otomasyonu.

**Özellikler:**
- TechCrunch, The Verge, BBC Tech RSS
- AI/teknoloji keyword filtresi
- GPT-4o Mini ile günlük bülten
- Gmail ile sabah e-posta gönderimi

**Gerekli Credential'lar:** `Gmail OAuth2` · `OpenAI API`

> ⚙️ RSS kaynaklarını ve e-posta adresini kendi tercihlerinize göre düzenleyin.

---

### 7. GitHub Issue Telegram Bildirici

GitHub reposunda issue veya PR açıldığında anında Telegram bildirimi gönderen otomasyon.

**Özellikler:**
- Issue, PR ve push event desteği
- Detaylı bildirim formatı (repo, başlık, kişi, link)
- Sadece "opened" eventları filtreler

**Gerekli Credential'lar:** `GitHub API` · `Telegram API`

> ⚙️ `YOUR_REPO_NAME` ve `YOUR_TELEGRAM_CHAT_ID` değerlerini güncelleyin.

---

### 8. Instagram DM AI Botu

Instagram hesabına gelen direkt mesajlara GPT ile otomatik yanıt veren webhook tabanlı bot.

**Özellikler:**
- Meta Webhook entegrasyonu
- Metin mesajı filtresi
- GPT-4o Mini ile kişiselleştirilmiş yanıt
- Instagram Graph API üzerinden DM gönderimi

**Gerekli Credential'lar:** `Instagram Page Access Token` · `OpenAI API`

> ⚠️ Instagram DM otomasyonu için Meta Developer hesabı ve onaylı bir uygulama gereklidir.

---

## 🛠️ Teknolojiler

| Servis | Kullanım |
|--------|----------|
| [n8n](https://n8n.io) | Workflow otomasyon platformu |
| [OpenAI GPT-4o Mini](https://openai.com) | AI dil modeli |
| [Telegram Bot API](https://core.telegram.org/bots/api) | Mesajlaşma botu |
| [Gmail API](https://developers.google.com/gmail) | E-posta otomasyonu |
| [YouTube Data API](https://developers.google.com/youtube) | Video bilgisi |
| [GitHub API](https://docs.github.com/en/rest) | Repo event takibi |
| [Instagram Graph API](https://developers.facebook.com/docs/instagram-api) | DM otomasyonu |
| [Serper API](https://serper.dev) | Web arama |

---

## 📄 Lisans

Bu projeler kişisel öğrenme ve geliştirme amaçlıdır. © 2026 [Murat Temiz](https://murattemiz.com)
