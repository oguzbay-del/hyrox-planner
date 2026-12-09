# HYROX Antrenman Planlayıcı — 4 Katmanlı Mimari & Backend Uygulama Planı

Bu doküman, tasarlanan **24 ekranlık (17 Masaüstü, 7 Mobil)** uygulamanın üretim ortamına taşınması için **4 katmanlı mimari planını**, **Web (`Next.js + TypeScript + Tailwind`) + iOS (`SwiftUI`) + Bağımsız Backend (`Fastify + WebSocket + Prisma`)** hedef yapısını ve hazır başlangıç kodlarını özetler.

---

## 1. 4 Katmanlı Uygulama Planı

### Katman 1: Tasarım Sistemi & İnteraktif Ön Yüz (Web: Next.js + Tailwind / iOS: SwiftUI)
- **Hedef İstemci Mimarisi:**
  - **Web (`web/`):** React + TypeScript + Next.js (App Router) + mevcut `DESIGN.md` & `tailwind.config.js` token'ları.
  - **iOS (`ios/`):** Native SwiftUI + Swift (Mobil Salon, Hızlı Kayıt, Zamanlayıcı, QR Okutma, Yarış Günü Cep Kartı).
  - **Mevcut Prototip:** `DESIGN.md`, `tailwind.config.js`, `components/` ve `screens/` altında **24 ekran** ve tüm ekranların üst başlığında ortak **Bildirim Zili** hazır.
- **Rol Ayrımı:**
  - **Admin:** `AdminYonetim` (Kayıtlı kullanıcı rolü değiştirme `ATHLETE | COACH | BOTH`, N:N ilişki izleme, tüm ekranlara duyuru yayını).
  - **Antrenör:** `AntrenorPaneli`, `SinifGrupYonetimi` (sınıf kurma + WhatsApp davet), `YoklamaTelafi` (Otomatik Telafi & Sessiz Saatler dahil), `FormVideoGeriBildirim`, `HyroxPlanner`, `SablonKutuphanesi`.
  - **Öğrenci Self-Servis:** `HyroxPlanner`, `YarisTakvimiTaper`, `SablonKutuphanesi`, `HaftalikTakvim`, `BildirimMerkezi`, `DersDisiHizliKayit`, `PerformansAnalitigi` (Sporcu PR & RPE Arşivi dahil), `YarisSimulasyonu`, `DoublesPartner`, `YarisGunuKarti`, `HyroxKuralKitabi`.
  - **Ortak Salon, Giriş & N:N Bağlantı:** `GirisEkrani` (ilk Google girişinde rol seçimi), `SporcuAntrenorEslesme`, `MobilQRKodOkut` (QR göster/okut + WhatsApp davet), `EgzersizZamanlayici` (Masaüstü/Mobil), `MobilSalonEkrani` (4'lü hızlı gezinme ızgarası).

### Katman 2: Gerçek Zamanlı Senkronizasyon (WebSocket / SSE)
- `WS /ws/live-class/:liveClassId` kanalı üzerinden:
  - `TIMER_TICK`: Antrenör konsolundan tüm salon TV ve mobil ekranlara saniyelik süre yayını.
  - `BLOCK_CHANGED`: Blok değiştiğinde otomatik **Spotify BPM** şarkı tetiklemesi (`SPOTIFY_TRACK_CHANGED`).
  - `SPLIT_RECORDED`: Öğrenci tur/split girdiğinde antrenör konsolunu anlık günceller.

### Katman 3: İş Mantığı & Entegrasyon API'si (`backend/src/server.ts`)
- **Google OAuth 2.0 & İlk Giriş Rol Seçimi:** `POST /api/auth/google`, `POST /api/auth/select-role` — İlk girişte `ATHLETE` / `COACH` seçimi; `PATCH /api/admin/users/:id/role` ile Admin üzerinden rol değiştirme.
- **N:N QR/WhatsApp Bağlantı & Çoklu Sınıf:** `POST /api/connections/invite`, `POST /api/connections/:id/respond`, `POST /api/groups`, `POST /api/groups/join/:token` (admin onayı olmadan karşılıklı kabul).
- **Admin Duyuru & Üst Bildirim Zili:** `POST /api/admin/broadcasts` — Tüm kullanıcılara veya rol gruplarına anlık bildirim yayını.
- **Spotify Connect & BPM Motoru:** `PUT /api/spotify/play-cue` — Blok fazına (`WARMUP`, `STATION`, `REST`, `FINISHER`) göre aktif salon cihazında şarkıyı `startOffsetMs` noktasından başlatır.
- **Yoklama & Otomatik Telafi:** `POST /api/live-classes/:id/attendance` — `ABSENT` sporcuya otomatik `ExtraAssignment` + `Notification` üretir. *(Giyilebilir cihaz webhook'ları kullanılmaz.)*

### Katman 4: Veri Katmanı (`backend/prisma/schema.prisma`)
- PostgreSQL + Prisma ORM üzerinde **23 ilişkisel tablo** ile hiçbir ekran veri modelsiz kalmaz.

---

## 2. GitHub Deposuna Aktarım Adımları

1. Kanvas üst araç çubuğundan **Export → ZIP** ile tüm çalışma alanını indirin.
2. ZIP içeriğini yerel klasöre açın (`backend/`, `screens/`, `docs/`, `DESIGN.md` hepsi içinde gelir).
3. GitHub deponuza gönderin:
   ```bash
   git init
   git add .
   git commit -m "feat: hyrox 4-layer architecture, 21 screens, prisma schema & backend starter"
   git branch -M main
   git remote add origin https://github.com/<kullanici>/<repo>.git
   git push -u origin main
   ```
4. Backend'i ayağa kaldırmak için:
   ```bash
   cd backend
   cp .env.example .env
   npm install
   npx prisma migrate dev --name init
   npm run dev
   ```
