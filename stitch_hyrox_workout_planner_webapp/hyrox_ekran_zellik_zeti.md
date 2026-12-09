# HYROX Ekran & Özellik Özeti (Living Spec)

> **Son Güncelleme:** 8 Aralık 2026  
> **Toplam Ekran:** 24 (17 Masaüstü, 7 Mobil)  
> **Veri & Bağlantı Stratejisi:** İlk Giriş Rol Seçimi + Admin Rol Yönetimi, Karşılıklı Onaylı N:N Eşleşme (QR + Sistem İçi + WhatsApp Davet), Çoklu Sınıf Üyeliği, Tüm Ekranlarda Üst Bildirim Zili & Admin Duyuru Yayını (Webhook Yok)

---

## 1. Planlama & Yarış Hazırlığı (7 Ekran)

| Ekran | Platform | Temel Özellikler & CX Akışı |
| :--- | :--- | :--- |
| **Google ile Giriş** | Masaüstü | Google OAuth 2.0 ile hızlı oturum açma, ilk girişte rol seçimi (Sporcu / Antrenör) ve ilgili çalışma alanına yönlendirme. |
| **Resmi Yarış Takvimi & Taper Planlayıcı** | Masaüstü | 2027 resmi HYROX yarış seçimi (Amsterdam, İstanbul, Berlin, Londra), canlı gün sayacı ve son 2 hafta otomatik Taper yük azaltma (`-%35` / `-%60`). |
| **HYROX Antrenman Planlayıcı** | Masaüstü | Kategori (Open/Pro/Doubles), seviye ve antrenman fazına göre istasyon yükü, koşu hacmi ve haftalık program üretimi. |
| **Haftalık Antrenman Takvimi** | Masaüstü | 7 günlük seans dağılımı, antrenman blokları ve Google/Apple Takvim (`.ics`) dışa aktarımı. |
| **HYROX Kural Kitabı & Ağırlık Standartları** | Masaüstü + Mobil | Open, Pro ve Doubles kategorilerine göre resmi istasyon ağırlıkları/mesafeleri, no-rep kriterleri ve zaman cezası rehberi. |
| **Yarış Günü Cep Kartı** | Mobil | Hedef koşu hızı, bitiş süresi, ısınma/beslenme zaman çizelgesi, Roxzone parkur haritası ve çanta kontrol listesi. |

---

## 2. Performans, Simülasyon & Takip (4 Ekran)

| Ekran | Platform | Temel Özellikler & CX Akışı |
| :--- | :--- | :--- |
| **Performans, Analitik & PR Profili** | Masaüstü | 5K temposundan yarış süresi tahmini, zayıf istasyon analizi, Karvonen nabız bölgeleri, akıllı yük artışı ve kişisel rekor (PR) / RPE arşivi. |
| **Yarış Simülasyonu & Split Kaydedici** | Masaüstü + Mobil | Solo ve Doubles modlarında 16 segmentlik yarış simülasyonu, split kaydı, Roxzone haritası ve yarış günü hidrasyon planı. |
| **Doubles Partner Koordinasyon** | Masaüstü | Doubles partnerleri arasında istasyon, mesafe ve tekrar paylaşımı ile hedef split dağılımı. |

---

## 3. Antrenman Uygulama & Ders Dışı Takip (6 Ekran)

| Ekran | Platform | Temel Özellikler & CX Akışı |
| :--- | :--- | :--- |
| **Egzersiz Zamanlayıcı** | Masaüstü + Mobil | Kronometre, EMOM ve interval modlarıyla istasyon ve blok zamanlayıcısı. |
| **Mobil Salon Companion** | Mobil | Dokun-tamamla istasyon listesi, blok sayacı ve seans sonu hızlı RPE kaydı. |
| **Ders Dışı Hızlı Kayıt** | Mobil | Antrenör ödevleri için tek linkle 15 saniyede ağırlık/süre, RPE ve his notu bildirimi. |
| **Öğrenci Bildirim & Ödev Merkezi** | Masaüstü | Bekleyen ders dışı ödevler, antrenör video geri bildirimleri ve admin duyuruları (tüm ekranların üstündeki bildirim zilinden erişilir). |
| **İstasyon Form & Video Geri Bildirim** | Masaüstü | Zaman damgalı teknik video inceleme ve form düzeltme notları. |

---

## 4. Antrenör, Sınıf, Davet & Admin (7 Ekran)

| Ekran | Platform | Temel Özellikler & CX Akışı |
| :--- | :--- | :--- |
| **Arama, QR & Karşılıklı Davet Merkezi** | Masaüstü + Mobil | Antrenör, sporcu veya arkadaş arama; mobilden QR kod gösterme/okutma, sistem içi davet ve WhatsApp linkiyle karşılıklı onaylı N:N bağlantı. |
| **Admin — N:N İlişki, Rol & Duyuru Merkezi** | Masaüstü | Kayıtlı kullanıcı rolü değiştirme (Sporcu / Antrenör / Çift Rol), N:N ilişkileri izleme ve tüm ekranların üst bildirim ziline anlık duyuru gönderme. |
| **Antrenör Yönetim Paneli** | Masaüstü | Sporcu listesi, haftalık uyum oranları, aktiflik, antrenman yükü ve kulüp özeti takibi. |
| **HYROX Şablon & Ödev Kütüphanesi** | Masaüstü | Hazır 8 haftalık programlar, 35 dk telafi paketleri ve istasyon drili şablonları. |
| **Sınıf, Grup & Davet Yönetimi** | Masaüstü | Antrenörlerin yeni sınıf kurması, sporcuların çoklu sınıflarda yer alması (N:N) ve WhatsApp davet linki paylaşımı. |
| **Ders Yoklama, Telafi & Sessiz Saat** | Masaüstü | Seans yoklaması, derse gelmeyen sporculara otomatik telafi ödevi tetikleme ve sessiz saat (`22:00–07:30`) ayarları. |

---

## Temel CX (Müşteri Deneyimi) Akışları

1. **Sporcu Yarış Hazırlık Akışı:** Giriş → Resmi Yarış & Taper Seçimi → Antrenman Planlayıcı → Haftalık Takvim (`.ics`) → Yarış Günü Cep Kartı & Kural Kitabı.
2. **Performans & Analitik Döngüsü:** Manuel / Takvim Kaydı → Performans, Analitik & PR Profili (Yük Artışı & Tahmin) → Yarış Simülasyonu.
3. **Ders Dışı Ödev & Geri Bildirim Döngüsü:** Yoklama / Şablon Atama → Öğrenci Bildirim Merkezi (Üst Zilden Erişim) → 15 Sn Hızlı Kayıt → Form Video Geri Bildirim → Antrenör Paneli.
4. **N:N Bağlantı & Rol Akışı:** İlk Google Girişi (Sporcu / Antrenör Seçimi) → QR / WhatsApp / Arama ile Karşılıklı Davet → Çoklu Sınıf & Veri Paylaşımı (Gerekirse Admin'den Rol Değişikliği).

---

## 5. Centr-Modeli Sıfır Sensörlü UI Bileşenleri & Güncellenen Ekranlar

| Ekran | Platform | Eklenen / Güncellenen Bileşenler |
| :--- | :--- | :--- |
| **Google ile Giriş & 60 Sn Kurulum** (`GirisEkrani.html`) | Masaüstü + Mobil | `OnboardingProgressBar` (4 adım), `GoalPresetSelector`, Haftalık Gün/5K Tempo, `EquipmentToggleGrid` (otomatik ikame önizlemeli), Ses/Ducking/Yansıtma tercihleri ve `PrimaryCtaDock`. |
| **Haftalık Takvim / Daily Hub** (`HaftalikTakvim.html`) | Masaüstü + Mobil | `TodayWorkoutHeroCard` ("Bugün Ne Yapacağım?"), `QuickSwapTrigger` (eksik ekipman ikame çekmecesi), **HYROX Starter (12H)** ve **HYROX Accelerator (12H)** şablonları, **4./8./10. Hafta Kilometre Taşları**, `MobilityMiniTile` (10 dk) ve Beslenme/Hidrasyon kartları. |
| **Antrenman Oynatıcısı** (`EgzersizZamanlayici.html` & `EgzersizZamanlayiciMobil.html`) | Masaüstü + Mobil | 7 durumlu Deterministik FSM + Drift-Free Monotonic Saat, `NextUpPreviewStrip`, `FormLoopPlayer` (6 sn teknik döngü), `AudioCueController` (Audio Ducking + T-10 / T-3,2,1), `AdvanceStepButton` (1.5 sn kilitli), `PAUSED` kontrol çubuğu ve **Antrenman Özeti & Kayıt** modalı (`SessionKpiRow`, `BlockBreakdownList`, `RpeSelectorScale`, `SaveAndReturnButton`). |
| **Performans & İlerleme Analitiği** (`PerformansAnalitigi.html`) | Masaüstü | **4., 8. ve 10. Hafta Yarış Simülasyonu Kilometre Taşı** süre kıyaslama grafiği (Yarım HYROX vs Tam HYROX gelişim eğrisi). |
