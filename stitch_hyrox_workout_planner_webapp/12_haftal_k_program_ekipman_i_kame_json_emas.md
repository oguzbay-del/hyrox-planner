# HYROX 12 Haftalık Program & Ekipman İkame JSON Şeması

Bu doküman; Centr tarzı kapalı devre (`standalone_offline`), harici GPS veya nabız sensörü gerektirmeyen **12 haftalık HYROX program bloklarını** ve eksik istasyon ekipmanları için **ekipman ikame (swap) kurallarını** tek bir doğrulanabilir JSON Schema (`https://hyrox-app.local/schemas/program-and-equipment-swap.v1.json`) altında tanımlar.

---

## 1. Şema Mimarisi ve Alan Kuralları

### 1.1 Üç Fazlı 12 Haftalık Blok Yapısı (`phases` & `weekly_templates`)
- **`phase_1_base` (Faz 1: Temel Kondisyon & Hareket Kalitesi — Hafta 1–4):** `focus: "base_endurance"`, `volume_multiplier: 0.8`, `intensity_rpe_range: [6, 7]`.
- **`phase_2_build` (Faz 2: İstasyon Gücü & Koşu Geçişleri — Hafta 5–8):** `focus: "station_strength_and_pace"`, `volume_multiplier: 1.0`, `intensity_rpe_range: [7, 9]`.
- **`phase_3_peak_taper` (Faz 3: Yarış Simülasyonu & Taper — Hafta 9–12):** `focus: "race_simulation_and_taper"`, `volume_multiplier: 0.9`, `intensity_rpe_range: [7, 10]`.
- **`is_milestone_week` & `milestone_label`:** 4. ve 8. haftalardaki Yarım/Tam HYROX kontrol simülasyonlarını işaretler.

### 1.2 Oynatıcı (FSM) Uyumlu Blok Modeli (`blocks`)
Her antrenman bloğu, deterministik antrenman oynatıcının durum makinesiyle doğrudan eşleşir:
- **`player_state`:** `WARMUP`, `RUNNING`, `STATION`, `REST`
- **`timing_mode`:**
  - `COUNTDOWN_SECONDS`: `target_seconds` geri sayar ve süre dolduğunda otomatik geçer.
  - `COUNTUP_TARGET`: `target_distance_m` veya `target_reps` hedefi taşır; kronometre yukarı sayar ve sporcu **"Bloğu Tamamla"** dokunuşunu yapana kadar sonraki bloğa geçmez.
- **`form_loop_id` & `voice_cue_start`:** 3–5 saniyelik sessiz form döngüsü ve blok başlangıcı sesli koçluk komutu.

### 1.3 Ekipman İkame Kuralları (`equipment_swap_rules`)
`skierg`, `rowerg`, `sled_push`, `sled_pull` ve `wall_ball` anahtarları için `missing_equipment_key`, `default_fallback_id` ve `alternatives[]` (`conversion_ratio`, `timing_mode_override`, `load_guidance`, `form_loop_id`, `voice_cue_note`) içerir.

---

## 2. Örnek Program & İkame JSON Çıktısı (`centr_style_hyrox_12w_v1`)

```json
{
  "schema_version": "1.0.0",
  "program_id": "centr_style_hyrox_12w_v1",
  "title": "12 Haftalık Kapalı Devre HYROX Hazırlık",
  "duration_weeks": 12,
  "integration_mode": "standalone_offline",
  "phases": [
    {
      "phase_id": "phase_1_base",
      "name": "Faz 1: Temel Kondisyon & Hareket Kalitesi",
      "weeks": [1, 2, 3, 4],
      "focus": "base_endurance",
      "volume_multiplier": 0.8,
      "intensity_rpe_range": [6, 7]
    },
    {
      "phase_id": "phase_2_build",
      "name": "Faz 2: İstasyon Gücü & Koşu Geçişleri",
      "weeks": [5, 6, 7, 8],
      "focus": "station_strength_and_pace",
      "volume_multiplier": 1.0,
      "intensity_rpe_range": [7, 9]
    },
    {
      "phase_id": "phase_3_peak_taper",
      "name": "Faz 3: Yarış Simülasyonu & Taper",
      "weeks": [9, 10, 11, 12],
      "focus": "race_simulation_and_taper",
      "volume_multiplier": 0.9,
      "intensity_rpe_range": [7, 10]
    }
  ],
  "weekly_templates": [
    {
      "week_number": 4,
      "phase_id": "phase_1_base",
      "is_milestone_week": true,
      "milestone_label": "4. Hafta Kontrol: Yarım HYROX Simülasyonu",
      "sessions": [
        {
          "session_id": "w4_d2",
          "day_index": 2,
          "title": "Koşu + SkiErg & Sled Push Odaklı Blok",
          "estimated_duration_min": 50,
          "mobility_included": true,
          "blocks": [
            {
              "block_id": "b1",
              "order": 1,
              "player_state": "WARMUP",
              "timing_mode": "COUNTDOWN_SECONDS",
              "target_seconds": 360,
              "target_distance_m": null,
              "target_reps": null,
              "movement_key": "dynamic_warmup",
              "required_equipment": [],
              "display_name": "Dinamik Isınma & Kalça/Ayak Bileği Mobilitesi",
              "target_rpe": 5,
              "form_loop_id": "loop_warmup_hip_ankle",
              "voice_cue_start": "Isınma başlıyor, 6 dakika."
            },
            {
              "block_id": "b2",
              "order": 2,
              "player_state": "RUNNING",
              "timing_mode": "COUNTUP_TARGET",
              "target_seconds": null,
              "target_distance_m": 1000,
              "target_reps": null,
              "movement_key": "run_segment",
              "required_equipment": [],
              "display_name": "1000m Koşu — Kontrollü Tempo",
              "target_rpe": 7,
              "form_loop_id": null,
              "voice_cue_start": "1000 metre koşu başlıyor. Bittiğinde butona bas."
            },
            {
              "block_id": "b3",
              "order": 3,
              "player_state": "STATION",
              "timing_mode": "COUNTUP_TARGET",
              "target_seconds": null,
              "target_distance_m": 50,
              "target_reps": null,
              "movement_key": "sled_push",
              "required_equipment": ["sled"],
              "display_name": "Sled Push 50m (4x12.5m)",
              "target_rpe": 8,
              "form_loop_id": "loop_sled_push_low_angle",
              "voice_cue_start": "50 metre Sled Push başlıyor. Alçak açı ve kısa adımlar."
            }
          ]
        }
      ]
    }
  ],
  "equipment_swap_rules": {
    "skierg": {
      "missing_equipment_key": "skierg",
      "default_fallback_id": "swap_ski_to_row_or_cable",
      "alternatives": [
        {
          "alternative_id": "swap_ski_to_row_or_cable",
          "title": "RowErg veya Yüksek Kablo / Bant Triceps-Lat Çekiş",
          "conversion_ratio": "1000m SkiErg -> 1000m RowErg veya 4x45 sn yüksek tempo kablo/bant çekiş",
          "timing_mode_override": null,
          "load_guidance": "Orta-yüksek direnç, gövde sabit ve kalçadan güç aktarımı",
          "form_loop_id": "loop_swap_cable_ski_pull",
          "voice_cue_note": "SkiErg yerine ikame hareket aktif."
        }
      ]
    },
    "rowerg": {
      "missing_equipment_key": "rowerg",
      "default_fallback_id": "swap_row_to_ski_or_kb_swing",
      "alternatives": [
        {
          "alternative_id": "swap_row_to_ski_or_kb_swing",
          "title": "SkiErg veya Kettlebell Swing + Tempo Koşu/Bisiklet",
          "conversion_ratio": "1000m RowErg -> 1000m SkiErg veya 60 KB Swing + 400m koşu/2 dk statik bisiklet",
          "timing_mode_override": "COUNTDOWN_SECONDS",
          "load_guidance": "Kalça menteşesi (hip hinge) net, alt sırta binmeden patlayıcı kalça uzatması",
          "form_loop_id": "loop_swap_kb_swing",
          "voice_cue_note": "RowErg yerine ikame blok uygulanıyor."
        }
      ]
    },
    "sled_push": {
      "missing_equipment_key": "sled",
      "default_fallback_id": "swap_sled_push_to_iso_hold_and_step",
      "alternatives": [
        {
          "alternative_id": "swap_sled_push_to_iso_hold_and_step",
          "title": "Ağır Dumbbell/Kettlebell Yürüyüşü + Duvar/Ağırlık İtişi",
          "conversion_ratio": "50m Sled Push -> 4x15m ağır çift el taşıma/yürüyüş + 4x20 sn ağırlıklı push-up/plank itiş",
          "timing_mode_override": "COUNTDOWN_SECONDS",
          "load_guidance": "Omuzlar aşağıda, karın duvarı gergin, küçük ve ritmik adımlar",
          "form_loop_id": "loop_swap_heavy_carry_push",
          "voice_cue_note": "Sled Push için salon ikamesi devrede."
        }
      ]
    },
    "sled_pull": {
      "missing_equipment_key": "sled",
      "default_fallback_id": "swap_sled_pull_to_bent_row_and_pull",
      "alternatives": [
        {
          "alternative_id": "swap_sled_pull_to_bent_row_and_pull",
          "title": "Ağır Bent-Over Row + Bant/Kablo Çekiş (Hand-over-Hand)",
          "conversion_ratio": "50m Sled Pull -> 4x12 Bent-Over Row + 4x20 sn ip/kablo çekiş",
          "timing_mode_override": "COUNTDOWN_SECONDS",
          "load_guidance": "Sırt düz, kürek kemikleri geride; çekişi kol yerine sırt ve bacak itişiyle destekle",
          "form_loop_id": "loop_swap_bent_row_pull",
          "voice_cue_note": "Sled Pull için salon ikamesi devrede."
        }
      ]
    },
    "wall_ball": {
      "missing_equipment_key": "wall_ball",
      "default_fallback_id": "swap_wall_ball_to_thruster_and_target_toss",
      "alternatives": [
        {
          "alternative_id": "swap_wall_ball_to_thruster_and_target_toss",
          "title": "Dumbbell/Kettlebell Thruster (veya Squat to Press)",
          "conversion_ratio": "100 Wall Ball -> 4-5 parça halinde toplam 80-100 Thruster/Squat-to-Press",
          "timing_mode_override": "COUNTUP_TARGET",
          "load_guidance": "Kalça kırılımı tam (paralel/altı), squat çıkış ivmesiyle omuz üstüne tek akışta itiş",
          "form_loop_id": "loop_swap_db_thruster",
          "voice_cue_note": "Wall Ball yerine Thruster ikamesi seçildi."
        }
      ]
    }
  }
}
```
