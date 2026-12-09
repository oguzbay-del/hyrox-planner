# HYROX Planner – Ekran ve Kullanıcı Akışı

Bu dosyadaki diyagramlar GitHub'da doğrudan render edilir (Mermaid).
Ekran ID'leri (E1–E30) ve geçişler, ekran spesifikasyonundan alınmıştır.
Kesin olarak bilinmeyen geçişler kesikli çizgiyle gösterilmiştir.

---

## 1. Genel Giriş ve Rol Yönlendirmesi

```mermaid
flowchart LR
    E1["E1 Google ile Giriş"]
    E1 -->|"Sporcu / Misafir"| E2["E2 Planlayıcı"]
    E1 -->|"Antrenör"| E18["E18 Antrenör Paneli"]
    E18 -.->|"Yetki varsa"| E29["E29 Admin Paneli"]
    E6["E6 Mobil Companion"] -.- E28["E28 Mobil QR"]
    E20["E20 Salon TV"]

    classDef salon fill:#fff3cd,stroke:#b58900
    classDef admin fill:#f8d7da,stroke:#842029
    class E20,E6,E28 salon
    class E29 admin
```

---

## 2. Sporcu – Program ve Antrenman Akışı (Ana Yol)

```mermaid
flowchart TD
    E2["E2 Planlayıcı<br/>4 adımlı kurulum"]
    E2 -->|"Takvim"| E3["E3 Haftalık Takvim"]
    E2 -->|"Yarış Takvimi"| E12["E12 Yarış & Taper"]
    E2 -->|"QR & Eşleşme"| E27["E27 Eşleşme"]
    E2 -.->|"TV Panosuna Geç (BİLİNMİYOR)"| E20["E20 Salon TV"]

    E3 -->|"Zamanlayıcıya Geç"| E4["E4 Zamanlayıcı (Masaüstü)"]
    E3 -.->|"Hızlı İkame Çekmecesi"| E3

    E4 -->|"Seans tamam, Takvime Dön"| E3
    E4 -->|"Analitik"| E10["E10 Performans Analitiği"]

    E4 -->|"Ekipman yok / Mobil"| E5["E5 Zamanlayıcı (Mobil)"]
    E5 -->|"İkame ile tamamla"| E3

    E17["E17 Bildirim & Ödev"] -->|"Hızlı Kayıt"| E7["E7 Ders Dışı Hızlı Kayıt"]
    E7 --> E10

    E10 -->|"Profil"| E11["E11 Sporcu Profili & PR"]
    E11 --> E10

    E17 -->|"Video Geri Bildirim"| E23["E23 Form & Video Geri Bildirim"]

    classDef ana fill:#d1e7dd,stroke:#0f5132
    class E2,E3,E4,E10 ana
```

---

## 3. Yarış Hazırlığı ve Simülasyon Akışı

```mermaid
flowchart TD
    E12["E12 Yarış Takvimi & Taper<br/>14 günlük plan"]
    E12 -->|"Yarış Günü Kartı (hedef seçiliyse)"| E13["E13 Yarış Günü Cep Kartı"]
    E12 -->|"Kural kontrolü"| E15["E15 Kural Kitabı"]

    E15 -->|"Simülasyonda Dene"| E8["E8 Yarış Simülasyonu"]
    E15 -->|"Form Videoları"| E23["E23 Form & Video"]

    E14["E14 Doubles Partner Planı"] -->|"Simülasyona Geç"| E8

    E8 -->|"Mobil saha kullanımı"| E9["E9 Simülasyon (Mobil)"]
    E9 -->|"Yarış Günü Kartı"| E13
    E8 -->|"Yarış sonrası"| E13

    E13 -->|"Analitik"| E10["E10 Performans Analitiği"]

    E16["E16 Kural Kitabı (Mobil)"]
    E9 -->|"Kural Kitabı"| E16
    E16 -->|"Yarış Günü Kartı"| E13
```

---

## 4. Antrenör – Ders Hazırlama ve Canlı Salon Akışı

```mermaid
flowchart TD
    E18["E18 Antrenör Paneli<br/>Riskli sporcu listesi"]

    E18 -->|"Ders Tasarlayıcı"| E19["E19 Ders & TV Tasarlayıcı"]
    E18 -->|"Şablon Kütüphanesi"| E22["E22 Şablon & Ödev"]
    E18 -->|"Yoklama & Telafi"| E24["E18 → E24 Yoklama"]
    E18 -->|"Video Geri Bildirim"| E23["E23 Form & Video"]
    E18 -->|"Grup Yönetimi"| E26["E26 Sınıf, Grup & Davet"]
    E18 -->|"Eşleşme & Onay"| E27["E27 Eşleşme"]
    E18 -.->|"Admin Yönetimi (yetki varsa)"| E29["E29 Admin Paneli"]

    E22 -->|"Hızlı Kayıt"| E7["E7 Hızlı Kayıt"]
    E19 -->|"Canlı Salon TV"| E20["E20 Canlı Salon TV"]
    E19 -->|"Mobil Companion"| E6["E6 Mobil Companion"]
    E19 -->|"Grup ataması"| E26

    E20 -->|"Tasarlayıcıya Dön"| E19
    E20 -.-> E21["E21 Canlı Ders Konsolu"]
    E21 -->|"Canlı TV Aç"| E20

    E6 -->|"TV Posteri"| E20
    E6 -->|"QR Bağlan"| E28["E28 Mobil QR"]
    E6 -->|"Yarış Kartı"| E13["E13 Yarış Günü Cep Kartı"]

    E24 -->|"Gelmedi → Telafi Ata"| E17["E17 Sporcu Bildirimi"]
    E23 -->|"Onayla / Düzelt"| E17

    classDef salon fill:#fff3cd,stroke:#b58900
    class E20,E21,E6 salon
```

---

## 5. Sınıf, QR Eşleşme ve Admin Akışı

```mermaid
flowchart TD
    E26["E26 Grup & Davet Üretimi"]
    E26 -->|"Mobil QR okutma"| E28["E28 Mobil QR"]
    E26 -->|"Arama & Onay"| E27["E27 Sporcu & Antrenör Eşleşme"]

    E28 -->|"Companion'a Dön"| E6["E6 Mobil Companion"]
    E28 -->|"Eşleşme Ekranı"| E27

    E27 -->|"İlişki inceleme"| E29["E29 Admin Yönetim Paneli"]

    E29 -->|"Rol değiştir / İlişki ata"| E29
    E29 -->|"Toplu Duyuru"| E29
    E29 -->|"Bildirim kuralları"| E30["E30 Bildirim Kuralları"]
    E29 -->|"Antrenör Paneli"| E18["E18 Antrenör Paneli"]

    E30 -->|"Kaydet"| EXIT(("Çıkış"))
    E29 -->|"İşlem sonrası"| EXIT
```

---

## 6. Karar Noktaları

```mermaid
flowchart TD
    A{"Kullanıcı rolü?"}
    A -->|"Sporcu / Misafir"| E2["E2 Planlayıcı"]
    A -->|"Antrenör"| E18["E18 Antrenör Paneli"]
    A -.->|"Admin (BİLİNMİYOR: doğrudan yönlendirme yok)"| E29["E29 Admin Paneli"]

    B{"Ekipman var mı?"}
    B -->|"Tam salon ekipmanı"| STD["Standart HYROX istasyonu<br/>SkiErg, Sled, Row"]
    B -->|"Ekipman yok"| SUB["İkame istasyonu<br/>E4 / E5 / E3"]

    C{"Ders katılımı?"}
    C -->|"Geldi"| OK["Yoklama tamamlanır<br/>Devamlılık artar"]
    C -->|"Gelmedi"| TELAFI["Telafi ataması<br/>E17'ye ödev düşer"]

    D{"Backend API erişilebilir mi?"}
    D -->|"Evet"| SRV["Veri sunucuya kaydedilir<br/>E4 / E10 / E29"]
    D -->|"Hayır"| LOCAL["localStorage yedeği<br/>veya uyarı toast'ı"]
```

---

## 7. Özel Durumlar ve Modal'lar

```mermaid
flowchart LR
    HELP["? Yardım Modalı<br/>(E1–E30 tüm ekranlar)"]
    SUMMARY["E4 Seans Özeti Modalı"]
    SUMMARY -->|"Takvime Dön"| E3["E3 Haftalık Takvim"]
    SWAP["Hızlı İkame Çekmecesi"] -->|"Uygula"| E3
    E3 -.->|"Açar"| SWAP
    E4["E4 Zamanlayıcı"] -.->|"Aktif istasyon bandı"| E4
    TOAST["Kaydetme / Duyuru Toast"] -.-> E11["E11 / E12 / E29"]
```

---

## 8. Terk Noktaları (Kullanıcının Ayrıldığı Yerler)

```mermaid
flowchart LR
    E1["E1 Giriş"] -.->|"Oturum açmadan çıkış"| X1(("Çıkış"))
    E4["E4 Zamanlayıcı"] -.->|"Seans ortasında durdurma"| X2(("Çıkış"))
    E5["E5 Mobil Sayaç"] -.->|"Seans ortasında durdurma"| X2
    E8["E8 Simülasyon"] -.->|"8×1000m tamamlanmadan"| X3(("Çıkış"))
    E9["E9 Simülasyon Mobil"] -.->|"Tamamlanmadan"| X3
    E29["E29 Admin"] --> X4(("Çıkış"))
    E30["E30 Bildirim Kuralları"] --> X4
```

---

## Notlar

- **Kesin olmayan geçişler:** E2 → E20 ("TV Panosuna Geç") kodda `#btn-quick-tv` olayıyla tanımlı; hedef ekran doğrulanmadı.
- **Admin giriş yolu:** E1'de doğrudan Admin yönlendirmesi yok; E18 veya E29 üzerinden erişiliyor.
- **Eksik sayfalar:** 404/500, boş durum ve yükleniyor iskeletleri projede tanımlı değil.
- **UX tutarsızlığı:** Masaüstü menüler ekrandan ekrana farklı; E2, E3, E4 güncel 7 maddeli menüyü kullanıyor.
