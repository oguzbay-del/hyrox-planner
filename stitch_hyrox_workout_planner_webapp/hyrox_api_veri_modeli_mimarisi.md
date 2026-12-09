# HYROX Antrenman Planlayıcı — Tam API & Veri Modeli Mimarisi

Bu doküman; uygulamadaki **tüm 29 ekranı** (22 Masaüstü, 7 Mobil) besleyen eksiksiz veri modelini, **ilk giriş rol seçimi + Admin rol yönetimi**, **karşılıklı onaylı N:N QR/WhatsApp bağlantıları**, **çoklu sınıf üyeliği**, **üst bildirim zili / Admin duyuru yayını** ve **Spotify BPM/Playlist senkronizasyonu** için REST API sözleşmesini ve gerçek zamanlı WebSocket olaylarını tanımlar *(giyilebilir cihaz webhook'ları kapsam dışıdır)*.

---

## 1. İlişkisel Veri Modeli (PostgreSQL / Prisma Şeması)

### 1.1 Çekirdek Kullanıcı, Rol, N:N Bağlantı & Çoklu Sınıf Modelleri
- **`User`**: `id (UUID PK)`, `googleSub (string unique)`, `email (string unique)`, `fullName (string)`, `avatarUrl (string?)`, `initialRole (ATHLETE | COACH | null)`, `activeRole (ATHLETE | COACH | BOTH | ADMIN)`, `qrInviteCode (string unique)`, `createdAt (DateTime)`
- **`UserConnection`** *(Karşılıklı Onaylı N:N Bağlantı — Admin Onayı Gerekmez)*: `id (UUID PK)`, `requesterUserId (FK → User.id)`, `targetUserId (FK → User.id)`, `relationType (COACH | ATHLETE | FRIEND)`, `channel (IN_APP | QR | WHATSAPP)`, `status (PENDING | APPROVED | REJECTED)`, `respondedAt (DateTime?)`, `createdAt (DateTime)`
- **`AthleteProfile`**: `id (UUID PK)`, `userId (FK → User.id)`, `level (BEGINNER | INTERMEDIATE | ADVANCED)`, `division (MEN_OPEN | WOMEN_OPEN | MEN_PRO | WOMEN_PRO | MEN_DOUBLES | WOMEN_DOUBLES | MIXED_DOUBLES)`, `targetRaceTimeMin (int)`, `thresholdPaceMinKm (decimal 4,2)`, `maxHr (int?)`, `restingHr (int?)`, `painZonesJson (JSONB)`
- **`GymGroup`** *(Antrenör Sınıfı & Kalıcı Davet)*: `id (UUID PK)`, `coachId (FK → User.id)`, `name (string)`, `divisionFocus (OPEN | PRO | DOUBLES | MIXED)`, `permanentInviteToken (string unique)`, `createdAt (DateTime)`
- **`GroupMembership`** *(N:N Çoklu Sınıf Üyeliği)*: `id (UUID PK)`, `groupId (FK → GymGroup.id)`, `athleteId (FK → AthleteProfile.id)`, `joinedViaToken (string)`, `status (ACTIVE | PAUSED)`, `joinedAt (DateTime)`

### 1.2 Planlama, Takvim, Şablon & Ders Dışı Ödev Modelleri
- **`TrainingPlan`**: `id (UUID PK)`, `athleteId (FK → AthleteProfile.id)`, `groupId (FK → GymGroup.id?)`, `templateSource (SCHIPHOL_DYNAMIC | HYROX_GORUCK_8W | CUSTOM)`, `totalWeeks (int 4..16)`, `weeklyDays (int 3..6)`, `startDate (Date)`, `raceDate (Date)`, `baseWeeks (int)`, `buildWeeks (int)`, `peakWeeks (int)`, `taperWeeks (int)`
- **`ScheduledSession`**: `id (UUID PK)`, `planId (FK → TrainingPlan.id)`, `weekNumber (int)`, `dayIndex (int 0..6)`, `phase (BASE | BUILD | PEAK | TAPER)`, `sessionMode (IN_CLASS | OFF_CLASS)`, `sessionType (SEANS_A | SEANS_B | SEANS_C | SEANS_D | MANUEL | REST)`, `title (string)`, `blocksJson (JSONB)`, `targetDurationMin (int)`, `isCompleted (boolean)`, `completedAt (DateTime?)`
- **`WorkoutTemplate`** *(Şablon & Ödev Kütüphanesi)*: `id (UUID PK)`, `authorCoachId (FK → User.id?)`, `category (GORUCK_8W | STATION_DRILL | RECOVERY | ENGINE)`, `title (string)`, `targetPhase (BASE | BUILD | PEAK | TAPER)`, `blocksJson (JSONB)`, `defaultPlaylistId (FK → WorkoutPlaylist.id?)`
- **`ExtraAssignment`** *(Tek Linkle Ders Dışı Ödev)*: `id (UUID PK)`, `coachId (FK → User.id)`, `athleteId (FK → AthleteProfile.id)`, `shareToken (string)`, `title (string)`, `targetSpec (string)`, `dueAt (DateTime)`, `spotifyPlaylistUri (string?)`, `status (PENDING | COMPLETED | OVERDUE)`
- **`ExtraAssignmentLog`** *(Ders Dışı Hızlı Kayıt)*: `id (UUID PK)`, `assignmentId (FK → ExtraAssignment.id)`, `athleteId (FK → AthleteProfile.id)`, `actualResult (string)`, `durationSec (int?)`, `rpe (int 1..10)`, `voiceNoteUrl (string?)`, `loggedAt (DateTime)`

### 1.3 Canlı Ders, Süre Tutma, Yoklama & TV Board Modelleri
- **`LiveClassSession`** *(Canlı Salon TV & Antrenör Konsolu)*: `id (UUID PK)`, `coachId (FK → User.id)`, `groupId (FK → GymGroup.id)`, `scheduledSessionId (FK → ScheduledSession.id?)`, `timerMode (FORTIME | AMRAP | EMOM | TABATA)`, `status (READY | RUNNING | PAUSED | FINISHED)`, `currentBlockIndex (int)`, `startedAt (DateTime?)`, `activePlaylistId (FK → WorkoutPlaylist.id?)`
- **`LiveStationProgress`**: `id (UUID PK)`, `liveClassId (FK → LiveClassSession.id)`, `athleteId (FK → AthleteProfile.id)`, `currentStation (int 1..8)`, `completedLaps (int)`, `lastSplitSec (int?)`, `coachNote (string?)`
- **`ClassAttendance`** *(Ders Yoklama & Otomatik Telafi)*: `id (UUID PK)`, `liveClassId (FK → LiveClassSession.id)`, `athleteId (FK → AthleteProfile.id)`, `status (PRESENT | ABSENT | EXCUSED)`, `autoMakeupAssignmentId (FK → ExtraAssignment.id?)`, `markedAt (DateTime)`
- **`WorkoutLog`**: `id (UUID PK)`, `sessionId (FK → ScheduledSession.id?)`, `athleteId (FK → AthleteProfile.id)`, `timerMode (FORTIME | AMRAP | EMOM | TABATA)`, `durationSec (int)`, `rpe (int 1..10)`, `splitsJson (JSONB)`, `coachApproved (boolean)`, `createdAt (DateTime)`

### 1.4 Spotify Müzik & BPM Senkronizasyon Modelleri
- **`SpotifyAccount`** *(OAuth 2.0 & Web Playback SDK)*: `id (UUID PK)`, `userId (FK → User.id)`, `spotifyUserId (string)`, `accessTokenEncrypted (text)`, `refreshTokenEncrypted (text)`, `productTier (PREMIUM | FREE)`, `activeDeviceId (string?)`, `expiresAt (DateTime)`
- **`WorkoutPlaylist`**: `id (UUID PK)`, `coachId (FK → User.id)`, `spotifyPlaylistUri (string)`, `title (string)`, `bpmRangeMin (int)`, `bpmRangeMax (int)`, `energyProfile (WARMUP | ENGINE | PEAK_SPRINT | COOLDOWN)`
- **`BlockTrackCue`** *(Blok Geçişinde Otomatik Şarkı/BPM Tetikleme)*: `id (UUID PK)`, `liveClassId (FK → LiveClassSession.id)`, `blockIndex (int)`, `blockPhase (WARMUP | STATION | REST | FINISHER)`, `targetBpm (int)`, `spotifyTrackUri (string)`, `trackTitle (string)`, `artistName (string)`, `startOffsetMs (int)`

### 1.5 Bildirim, Video Geri Bildirim, Yarış, Doubles & Rapor Modelleri
- **`Notification`** *(Öğrenci Bildirim Merkezi)*: `id (UUID PK)`, `recipientUserId (FK → User.id)`, `type (OFF_CLASS_ASSIGNED | COACH_COMMENT | REMINDER | MAKEUP_AUTO | RACE_ALERT)`, `title (string)`, `body (string)`, `actionUrl (string)`, `isRead (boolean)`, `createdAt (DateTime)`
- **`NotificationRule`** *(Akıllı Bildirim Kuralları)*: `id (UUID PK)`, `coachId (FK → User.id)`, `groupId (FK → GymGroup.id?)`, `triggerType (BEFORE_DUE_HOURS | INACTIVE_HOURS | ABSENT_AUTO_MAKEUP)`, `thresholdValue (int)`, `quietHoursStart (string)`, `quietHoursEnd (string)`, `isEnabled (boolean)`
- **`FormVideoFeedback`** & **`VideoTimestampNote`**: `id (UUID PK)`, `athleteId (FK → AthleteProfile.id)`, `coachId (FK → User.id)`, `stationNumber (int 1..8)`, `videoUrl (string)`, `durationSec (int)`, `notes ([{ timestampSec, comment, createdAt }])`
- **`StationBenchmark`**: `id (UUID PK)`, `athleteId (FK → AthleteProfile.id)`, `stationNumber (int 1..8)`, `bestTimeSec (int?)`, `maxWeightKg (decimal 5,2?)`, `efficiencyScore (int 0..100)`, `isWeakPoint (boolean)`
- **`RaceSimulation`**: `id (UUID PK)`, `athleteId (FK → AthleteProfile.id)`, `mode (SOLO | DOUBLES)`, `totalTimeSec (int)`, `segmentsJson (JSONB)`
- **`DoublesPair`** & **`DoublesSplitPlan`**: `id (UUID PK)`, `athleteAId (FK → AthleteProfile.id)`, `athleteBId (FK → AthleteProfile.id)`, `division (MEN_DOUBLES | WOMEN_DOUBLES | MIXED_DOUBLES)`, `stationAllocationJson (JSONB)`, `targetFinishSec (int)`
- **`RaceDayChecklist`**: `id (UUID PK)`, `athleteId (FK → AthleteProfile.id)`, `raceName (string)`, `waveStartTime (DateTime)`, `itemsJson (JSONB)`, `paceCardJson (JSONB)`
- **`ClubWeeklyReport`**: `id (UUID PK)`, `coachId (FK → User.id)`, `weekStartDate (Date)`, `attendanceRatePct (decimal 5,2)`, `offClassCompletionPct (decimal 5,2)`, `raceReadyAthletesCount (int)`, `summaryJson (JSONB)`
- **`AdminBroadcast`** *(Admin Duyuru Yayını)*: `id (UUID PK)`, `adminUserId (FK → User.id)`, `targetAudience (ALL | COACHES | ATHLETES)`, `title (string)`, `body (string)`, `sentAt (DateTime)`
- **`IntegrationToken`**: `id (UUID PK)`, `userId (FK → User.id)`, `provider (SPOTIFY)`, `accessTokenEncrypted (text)`, `lastSyncedAt (DateTime?)`

---

## 2. Spotify Şarkı & BPM Senkronizasyon Mimarisi

1. **Bağlantı (Coach Premium + Web Playback SDK):** Antrenör `SpotifyAccount` üzerinden OAuth 2.0 ile bağlanır (`streaming`, `user-read-playback-state`, `user-modify-playback-state`, `playlist-read-private`).
2. **Blok–BPM Eşleştirmesi:** Antrenman planındaki her blok (`WARMUP`, `STATION`, `REST`, `FINISHER`) bir `BlockTrackCue` kaydına bağlanır. Örn: Isınma `118 BPM`, Sled Push/EMOM `142 BPM`, Dinlenme `98 BPM`.
3. **Otomatik Geçiş (Timer → Spotify):** `CanliSalonTV` veya `AntrenorCanliKonsol` zamanlayıcısı yeni bloğa geçtiği anda backend `PUT /api/spotify/play-cue` çağrısını tetikler; Spotify Connect API üzerinden salon hoparlöründeki aktif cihazda ilgili şarkı/BPM listesi `startOffsetMs` noktasından başlar.
4. **Ders Dışı Öğrenci Dinleme:** Öğrenci `DersDisiHizliKayit` veya `MobilSalonEkrani` üzerinden ödevini açtığında, ödeve bağlı `spotifyPlaylistUri` derin link (`https://open.spotify.com/playlist/...`) ile doğrudan öğrencinin Spotify uygulamasında açılır.

---

## 3. REST API & Gerçek Zamanlı WebSocket Sözleşmesi

### Kimlik, İlk Giriş Rol Seçimi & Admin Rol Yönetimi
- `POST /api/auth/google` — Google ID token doğrulama; ilk girişte `requiresRoleSelection: true` döner.
- `POST /api/auth/select-role` — İlk Google girişinde `ATHLETE` veya `COACH` rolünü seçer ve JWT oturumunu günceller.
- `PATCH /api/admin/users/:id/role` — Admin tarafından kayıtlı kullanıcının rolünü (`ATHLETE | COACH | BOTH`) değiştirir.
- `POST /api/admin/broadcasts` — Admin duyurusunu tüm ekranların üst bildirim ziline (`Notification`) yayınlar.

### N:N QR/WhatsApp Bağlantı & Çoklu Sınıf Yönetimi
- `GET /api/users/search` — Antrenör, sporcu veya arkadaş arama.
- `POST /api/connections/invite` | `POST /api/connections/:id/respond` — QR, sistem içi veya WhatsApp linkiyle karşılıklı onaylı N:N bağlantı (`COACH | ATHLETE | FRIEND`, admin onayı gerekmez).
- `POST /api/groups` | `GET /api/groups/:groupId/invite-link` — Antrenör sınıfı ve kalıcı davet linki üretimi.
- `POST /api/groups/join/:token` — Öğrenciyi tek tıkla çoklu sınıfa (`GroupMembership`) bağlar.

### Canlı Ders, TV Panosu, Yoklama & Spotify
- `POST /api/live-classes` | `PATCH /api/live-classes/:id/state` — Canlı ders başlatma, duraklatma ve blok ilerletme.
- `WS /ws/live-class/:id` — `TIMER_TICK`, `BLOCK_CHANGED`, `SPLIT_RECORDED`, `SPOTIFY_TRACK_CHANGED` olaylarını TV Panosu, Antrenör Konsolu ve Mobil Salon arasında senkronize eder.
- `POST /api/live-classes/:id/attendance` — Yoklama alır; `ABSENT` işaretlenen öğrencilere otomatik `ExtraAssignment` + `Notification` üretir.
- `POST /api/spotify/connect` | `PUT /api/spotify/play-cue` | `GET /api/spotify/playlists` — Spotify OAuth, BPM playlist listesi ve blok bazlı otomatik şarkı geçişi.

### Ders Dışı Ödev, Bildirim, Video, Doubles & Raporlar
- `POST /api/assignments/extra` | `POST /api/assignments/:id/quick-log` — Antrenör ders dışı ödev atar; öğrenci 15 sn'de sonuç + RPE + sesli not kaydeder.
- `GET /api/notifications` | `POST /api/notification-rules` — Üst bildirim zili / bildirim kutusu ve antrenör akıllı hatırlatma kuralları.
- `POST /api/video-feedback` | `POST /api/video-feedback/:id/notes` — İstasyon form videosu yükleme ve saniye damgalı antrenör notu.
- `PUT /api/doubles/pair` | `PUT /api/race-day/checklist` | `GET /api/reports/club-weekly` — Doubles paylaşımı, yarış günü cep kartı ve kulüp haftalık özeti.

---

## 5. Centr-Modeli Sıfır Sensörlü Kurulum, Ekipman İkame & FSM Oturum Kaydı Kontratları

### A. Onboarding & Ekipman Envanteri (`POST /api/v1/athletes/onboarding`)
- **Amaç:** Harici saat/sensör eşleştirmesi olmadan 4 adımlı kurulumu (`goal`, `raceDate`, `weeklyDays`, `pace5k`, `equipmentInventory`, `audioPrefs`) kaydetmek ve 12 haftalık `STARTER` / `ACCELERATOR` programını oluşturmak.
- **İstek Gövdesi (JSON):**
  - `goalPreset`: `"FIRST_TIMER" | "OPEN_TARGET" | "PRO_PREP" | "ENGINE_BUILDER"`
  - `raceDate`: `ISO-8601 | null` (null ise standart 12 haftalık blok başlatılır)
  - `weeklyDays`: `3 | 4 | 5 | 6`
  - `division`: `"MEN_OPEN" | "WOMEN_OPEN" | "MEN_PRO" | "WOMEN_PRO" | "DOUBLES"`
  - `pace5kSec`: `number`
  - `missingEquipment`: `Array<"SkiErg" | "RowErg" | "Sled" | "WallBall">`
  - `audioPrefs`: `{ voiceCues: boolean, audioDucking: boolean, castMode: boolean }`

### B. Ekipman İkame Kuralı (`EquipmentSwapRule`)
- Eksik ekipmanlar `WorkoutSession` derlenirken otomatik eşleştirilir:
  - `SkiErg` → `Band Pull-Down / Slam Ball`
  - `RowErg` → `Shuttle Run / Burpee`
  - `Sled` → `Ağır Dumbbell Yürüyüşü / Bant İtişi`
  - `WallBall` → `Dumbbell Thruster & Lunge`

### C. Deterministik FSM Oturum & Split Kaydı (`POST /api/v1/workouts/fsm-session`)
- **Amaç:** Drift-free monotonik saat (`performance.now()` delta) ile ölçülen tüm blok sürelerini, duraklatma toplamını, atlanan blokları ve seans sonu RPE/not bilgisini kalıcı hale getirmek.
- **İstek Gövdesi (JSON):**
  - `sessionStartTime`, `sessionEndTime`: `ISO-8601`
  - `totalElapsedSec`: `number`
  - `totalPausedSec`: `number`
  - `estimatedKcal`: `number`
  - `rpe`: `1..10`
  - `note`: `string`
  - `splits`: `Array<{ blockIndex, state: "WARMUP"|"RUNNING"|"STATION"|"REST", stationName, swappedFrom?: string, splitSec, totalSec, skipped: boolean }>`
- **İleriye Dönük Uyumluluk:** İleride `HealthKit` / `Garmin` entegrasyonu eklendiğinde aynı `splits` ve `totalElapsedSec` şeması üzerine harici HR/GPS alanları opsiyonel olarak beslenir.
