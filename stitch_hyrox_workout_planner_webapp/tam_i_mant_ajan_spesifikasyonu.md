# HYROX Schiphol — Tam İş Mantığı & Ajan Uygulama Spesifikasyonu

Bu doküman, bir yazılım ajanının (**Claude / Codex / Cursor / Copilot**) projeyi sıfır belirsizlikle tam çalışan ürüne dönüştürebilmesi için tüm deterministik formülleri, durum makinelerini, yetkilendirme kurallarını ve uç durumları tanımlar.

---

## 1. Rol, İlk Giriş & N:N Yetkilendirme Kuralları (`Role: COACH | ATHLETE | BOTH | ADMIN`)
- **İlk Google Girişi & Rol Seçimi:**
  - Kayıtlı kullanıcı ilk kez Google ile giriş yaptığında `initialRole` boşsa (`null`), `Sporcu` veya `Antrenör` rolünden birini seçerek devam eder; bu seçim `activeRole` olarak kaydedilir.
  - **Admin Rol Değişikliği:** Sistem yöneticisi (`ADMIN`), `AdminYonetim` ekranından herhangi bir kullanıcının aktif rolünü `ATHLETE`, `COACH` veya `BOTH` (`Sporcu + Antrenör`) olarak değiştirebilir.
- **N:N Karşılıklı Bağlantı & Çoklu Sınıf (Admin Onayı Gerekmez):**
  - Kullanıcılar arama, kişisel QR kod (`MobilQRKodOkut`) veya WhatsApp davet linki ile birbirini `COACH`, `ATHLETE` veya `FRIEND` olarak davet edebilir.
  - Karşı taraf daveti kabul ettiğinde (`status = APPROVED`) veri ve sınıf paylaşımı admin onayı beklemeden otomatik başlar.
  - Bir sporcu birden fazla antrenörün sınıfına (`GroupMembership`) eşzamanlı üye olabilir.
- **ADMIN (Sistem Yöneticisi):**
  - Kullanıcı rollerini günceller, N:N bağlantıları ve sınıfları izler, tüm ekranların üst bildirim ziline anlık duyuru (`ALL | COACHES | ATHLETES`) yayınlar.
- **COACH (Antrenör):**
  - `GymGroup` ve kalıcı `permanentInviteToken` oluşturur; WhatsApp paylaşım metni (`https://wa.me/?text=...`) üretir.
  - `LiveClassSession` başlatır, blok ilerletir, `ClassAttendance` alır, `SpotifyAccount` bağlar ve `BlockTrackCue` tetikler.
  - `ExtraAssignment` atar, `FormVideoFeedback` üzerine zaman damgalı not düşer, `NotificationRule` tanımlar.
- **ATHLETE (Öğrenci — Self-Servis + Atamalı):**
  - Kalıcı davet linkiyle (`/join/:token`) veya QR kodla sınıflara/antrenörlere bağlanır.
  - **Self-Servis:** Kendi `TrainingPlan` kaydını oluşturabilir (`SCHIPHOL_DYNAMIC` veya `HYROX_GORUCK_8W`), `SablonKutuphanesi` üzerinden kendi takvimine program ekleyebilir, `YarisSimulasyonu`, `DoublesPartner`, `YarisGunuKarti` ve `SporcuProfili` ekranlarını bağımsız yönetir.
  - **Ders Dışı Kayıt:** Antrenörün atadığı `ExtraAssignment` için `actualResult`, `durationSec`, `rpe (1..10)` girer.

---

## 2. Deterministik Planlama & Antrenman Matematiği (`backend/src/services/hyroxEngine.ts`)

### 2.1 Seviye & Faz Çarpanları
- `LEVEL_MULTIPLIER`: `BEGINNER = 0.65`, `INTERMEDIATE = 0.85`, `ADVANCED = 1.00`
- `PHASE_MULTIPLIER`: `BASE = 0.75`, `BUILD = 0.90`, `PEAK = 1.00`, `TAPER = 0.55`
- **Faz Dağılımı (`totalWeeks`: 4–16):**
  - `baseWeeks = Math.max(1, Math.round(totalWeeks * 0.35))`
  - `buildWeeks = Math.max(1, Math.round(totalWeeks * 0.35))`
  - `peakWeeks = Math.max(1, Math.round(totalWeeks * 0.20))`
  - `taperWeeks = Math.max(1, totalWeeks - (baseWeeks + buildWeeks + peakWeeks))`
- **Yarış Tarihi:** `raceDate = startDate + (totalWeeks * 7 - 1) gün`

### 2.2 Koşu Hızı Formülleri (`dk/km`)
- `targetRaceRunMinKm = +(thresholdPaceMinKm * 1.17).toFixed(2)`
- `zone2MinKm = +(thresholdPaceMinKm * 1.15).toFixed(2)`
- `compromisedMinKm = +(thresholdPaceMinKm * 1.05).toFixed(2)`
- **Karvonen Nabız Bölgeleri (`maxHr`, `restingHr`):**
  - `hrReserve = maxHr - restingHr`
  - `Zone 2 (Aerobic Base)`: `restingHr + hrReserve * 0.60 .. 0.70`
  - `Zone 3 (Tempo)`: `restingHr + hrReserve * 0.70 .. 0.80`
  - `Zone 4 (Threshold / HYROX Race)`: `restingHr + hrReserve * 0.80 .. 0.90`

### 2.3 Resmi 8 İstasyon Ağırlık Matrisi (`division × levelMultiplier`)
1. **SkiErg:** `1000m` (tüm kategoriler)
2. **Sled Push (50m):** `MEN_PRO 202kg`, `MEN_OPEN 152kg`, `WOMEN_PRO 152kg`, `WOMEN_OPEN 102kg`
3. **Sled Pull (50m):** `MEN_PRO 153kg`, `MEN_OPEN 103kg`, `WOMEN_PRO 103kg`, `WOMEN_OPEN 78kg`
4. **Burpee Broad Jump:** `80m`
5. **Rowing:** `1000m`
6. **Farmers Carry (200m):** `MEN_PRO 2×32kg`, `MEN_OPEN 2×24kg`, `WOMEN_PRO 2×24kg`, `WOMEN_OPEN 2×16kg`
7. **Sandbag Lunges (100m):** `MEN_PRO 30kg`, `MEN_OPEN 20kg`, `WOMEN_PRO 20kg`, `WOMEN_OPEN 10kg`
8. **Wall Balls:** `MEN_PRO 9kg (100)`, `MEN_OPEN 6kg (100)`, `WOMEN_PRO 6kg (100)`, `WOMEN_OPEN 4kg (75)`
- *Antrenman Hedef Yükü:* `Math.round(officialKg * levelMultiplier * phaseMultiplier)` (en yakın 2 kg katına yuvarlanır).

---

## 3. Akıllı Yük Artışı, Yoklama & Otomatik Telafi (`backend/src/services/coachAndNotifications.ts`)

1. **Akıllı Yük Artışı:** Aynı sporcu son 2 ardışık `WorkoutLog` kaydında `rpe <= 6` girdiyse, bir sonraki `BUILD` veya `PEAK` haftasında istasyon yükü **+%5** artırılır ve sporcuya `LOAD_PROGRESSION` bildirimi düşer.
2. **Yoklama → Otomatik Telafi Kuralı:**
   - Antrenör `YoklamaTelafi` ekranında sporcuyu `ABSENT` işaretlediğinde, `NotificationRule(triggerType = ABSENT_AUTO_MAKEUP)` aktifse sistem otomatik olarak:
     - Bir adet `ExtraAssignment` (`title = "Telafi: Compromised Run + Wall Ball 100"`, `dueAt = +48 saat`) oluşturur.
     - Sporcuya `MAKEUP_AUTO` bildirimi gönderir.
3. **Sessiz Saat Koruması:** `22:00 – 07:30` arasındaki otomatik hatırlatmalar kuyruğa alınır ve `07:31`'de gönderilir (antrenörün manuel gönderdiği acil notlar hariç).

---

## 4. Canlı Ders Zamanlayıcısı & Spotify Connect BPM Senkronizasyonu (`backend/src/services/spotifyAndLiveClass.ts`)

- **Durum Makinesi:** `READY → RUNNING ↔ PAUSED → FINISHED`
- **Blok Geçişi Tetikleyicisi:**
  1. Zamanlayıcı `currentBlockIdx` değerini artırdığında veya antrenör `Sonraki Blok` bastığında:
  2. İlgili `BlockTrackCue` kaydı bulunur (`WARMUP ~118 BPM`, `STATION ~144 BPM`, `REST ~98 BPM`, `FINISHER ~152 BPM`).
  3. Antrenörün `SpotifyAccount.accessTokenEncrypted` anahtarı çözülür; süresi dolmuşsa `refreshTokenEncrypted` ile yenilenir.
  4. Spotify Connect API (`PUT https://api.spotify.com/v1/me/player/play`) çağrılarak `uris: [cue.spotifyTrackUri]` ve `position_ms: cue.startOffsetMs` gönderilir.
  5. WebSocket odasındaki (`WS /ws/live-class/:id`) tüm `CanliSalonTV`, `AntrenorCanliKonsol` ve `MobilSalonEkrani` istemcilerine `BLOCK_CHANGED` + `SPOTIFY_TRACK_CHANGED` olayı yayınlanır.

---

## 5. Yarış Tahmincisi & Zayıf İstasyon Teşhisi (`hyroxEngine.ts`)
- `predictedFinishSec = (8 * 1000mRunPaceSec) + sum(8 * stationTargetSec) + roxzoneTotalSec`
- `efficiencyScore = clamp(0, 100, Math.round((benchmarkTargetSec / actualBestTimeSec) * 100))`
- En düşük `efficiencyScore` değerine sahip 2 istasyon `isWeakPoint = true` olarak işaretlenir ve `AntrenorPaneli` + `PerformansAnalitigi` ekranlarında kırmızı uyarı ile gösterilir.

---

## 6. Centr-Modeli Sıfır Sensörlü Akış, Ekipman İkame Motoru & Deterministik Oynatıcı FSM

### A. 60 Saniyelik 4 Adımlı Onboarding (`GirisEkrani.html`)
- **Adım 1 (Hedef & Tarih):** `First Timer (12H Starter)`, `Open Target (Sub 1:25)`, `Pro Prep (Sub 1:10)`, `Engine Builder` seçilir; yarış tarihi girilirse haftalık geri sayım otomatik hesaplanır.
- **Adım 2 (Haftalık Gün & Tempo):** `3 / 4 / 5 / 6` gün ve 5K tahmini tempo girilir.
- **Adım 3 (Ekipman Envanteri & İkame Kuralı):** `SkiErg`, `RowErg`, `Sled Push/Pull`, `Wall Ball & Sandbag/KB` işaretlenir. Eksik işaretlenen her ekipman için varsayılan ikame kuralı atanır:
  - `SkiErg Yok` → `Band Pull-Down / Slam Ball`
  - `RowErg Yok` → `Shuttle Run / Burpee`
  - `Sled Push/Pull Yok` → `Ağır Dumbbell Yürüyüşü / Bant İtişi`
  - `Wall Ball / Sandbag Yok` → `Dumbbell Thruster & Lunge`
- **Adım 4 (Ses & Ekran Tercihi):** Sesli koçluk (T-10, T-3,2,1, T=0), Audio Ducking ve Büyük Ekran Yansıtma tercihi `hyrox_onboarding_v1` olarak yerel diske (offline-first) kaydedilir.

### B. Deterministik Antrenman Oynatıcısı Durum Makinesi (FSM) (`EgzersizZamanlayici.html`, `EgzersizZamanlayiciMobil.html`)
- **7 Durum:** `IDLE` → `WARMUP` → `RUNNING` → `STATION` → `REST` ↔ `PAUSED` → `COMPLETED`
- **Zaman Kaymasız Monotonik Saat (Drift-Free Monotonic Clock):**
  - Tick tabanlı (`counter += 1`) sayım yasaktır.
  - Her blok başlangıcında `performance.now()` referans alınır: `Geçen Süre = (Şu Anki Sistem Zamanı - Blok Başlangıç Zamanı) - Blok İçi Duraklatma Süresi`.
  - `visibilitychange` dinleyicisi ile ekran kilitlenip geri açıldığında sayaç gerçek zamanla milisaniye hassasiyetinde eşleşir; `navigator.wakeLock` ile ekran uyanık tutulur.
- **Hibrit Blok Zamanlama:**
  - `TARGET_DRIVEN` (1000m Koşu, 50m Sled, 100 Wall Ball): `00:00`'dan yukarı sayar; çift dokunuş hatasını önlemek için `COMPLETE_BLOCK` ("Sonraki Blok →") butonunda **1.5 saniyelik debounce/cooldown** uygulanır; hedef süre aşılırsa sayaç durmaz, uyarı tonuna döner.
  - `TIME_DRIVEN` (Isınma, Dinlenme, EMOM, AMRAP): Geri sayar ve `00:00` olduğunda otomatik `TIMER_EXPIRED` tetikler.
- **Duraklatma (`PAUSED`) Yan Etkileri:** `previousState` ve `pauseStartTimestamp` saklanır; devam edildiğinde `totalPausedDuration += (now - pauseStartTimestamp)` hesaplanır. `SKIP_CURRENT_BLOCK` (`skipped: true`) ve `FINISH_EARLY` desteklenir.
- **Audio Ducking & Kritik Sesli Uyarılar:**
  - `T-10 sn`: `"10 saniye. Sıradaki istasyon: ..."` (TTS / `speechSynthesis`)
  - `T-3, 2, 1 sn`: Yüksek frekanslı (`1200 Hz`) akustik bip tonu
  - `T=0`: Başlangıç komutu ve teknik ipucu
