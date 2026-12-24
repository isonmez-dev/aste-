# ASTE — Astrological Simulation and Testing Environment

> **GİZLİLİK UYARISI:** Bu depo kişisel doğum verileri, yaşam olay kayıtları, aile ve finansal notlar içerir. GitHub üzerinde mutlaka **Private (Gizli)** depo olarak barındırılmalıdır.

**ASTE**, Vedik astroloji (Jyotish) zamanlama tekniklerini geriye dönük aşırı uyum (*overfitting*) ve seçici yorumlama olmadan, önceden dondurulmuş (*pre-registered*) ve yanlışlanabilir kurallarla test etmek için oluşturulmuş kişisel bir deney arşividir.

Git ve GitHub, ASTE metodolojisi için kriptografik zaman damgası sağlar: her commit ve release etiketi, kuralların sonuçlardan *önce* yazıldığını ve dondurulmuş dosyalara sonradan dokunulmadığını kanıtlar.

---

## Depo Yapısı

```text
aste/
├── manifest.txt                       # 10 kaynak dosya + 3 paket için SHA-256 kayıtları
├── docs/                              # Ayrıştırılmış 10 kanonik Markdown dosyası (UTF-8, LF)
│   ├── 01-data/
│   │   ├── golden-truth.md            # Saf harita verisi (D1, vargalar, yoga, Vimsottari, Varshaphal)
│   │   ├── aste-2027-yillik.md        # 2027 Tajika, Tithi Pravesha, Chara Dasha ve prospektif başlıklar
│   │   └── aste-saat-notu.md          # 08:25–08:30 saat duyarlılığı analizi
│   ├── 02-rules-and-history/
│   │   ├── aste.md                    # ASTE v1.1 kuralları, Blind-Spot Protokolü ve ön kayıtlar
│   │   ├── aste-events.md             # Olay günlüğü, Bölüm 9 kalibrasyonu ve Bölüm 9.7 transit testi
│   │   └── aste-v12-klasik-kalibrasyon.md  # v1.2 varga/Navatara kalibrasyonu (puansız)
│   └── 03-live-tracking/
│       ├── aste-errata-indeks.md      # Yürürlükteki standartlar ve errata indeksi (ilk okunan dosya)
│       ├── aste-takip.md              # Aktif canlı takip defteri (yeni ekler buraya yazılır)
│       ├── arac_satis_alis_kayit.md   # Bölüm 14 araç satışı/alışı ön kaydı ve ekleri
│       └── aste-finans.md             # İleriye dönük Finans / Gelir ön kaydı
├── packets/                           # Yapay zekâ oturumları için 3 birleşik orijinal paket
│   ├── 01_veri_ve_harita.md
│   ├── 02_kurallar_ve_gecmis.md
│   └── 03_canli_takip.md
├── raw/                               # Değiştirilmemiş ham JHora çıktıları (TXT & PDF)
├── scripts/
│   └── verify_manifest.py             # SHA-256 bütünlük doğrulama betiği
└── .github/
    ├── workflows/verify-integrity.yml # Push/PR'da otomatik SHA-256 doğrulama (CI)
    └── ISSUE_TEMPLATE/                # Olay kaydı ve ön kayıt Issue şablonları
```

---

## Çalışma Referansı ve Dondurulmuş Durum

- **Birincil Doğum Saati Referansı:** `08:25:00` (belirsizlik aralığı `08:25:00–08:30:00`)
- **Ayanamsa ve Yıl Standardı:** Pushya Paksha Ayanamsa (PPA) — JHora varsayılan takvim
- **Birincil Skor Katmanı:** Vimsottari Pratyantardasha (PD), D-1 dar gösterge seti
- **Okuma Sırası:** Önce `docs/03-live-tracking/aste-errata-indeks.md` okunur; dondurulmuş dosyalardaki eski satırlar silinmez, yeni ekler `docs/03-live-tracking/aste-takip.md` sonuna eklenir.

### Yaklaşan Ana Testler ve Saat Hakem Şeritleri (2027)

| Pencere / Şerit | Tarih (İstanbul) | Rol |
|---|---|---|
| **Saat Hakem Şeridi #1** | `03.01.2027 – 11.01.2027` | `08:25` vs `08:26:30–08:30` erken açılış kontrolü |
| **Satürn-PD (Birincil Test)** | `11.01.2027 00:52 → 27.03.2027 10:56` | Kariyer/statü/iş düzeni (4 sabit sonuç: dikey, yatay, birleşik, null) |
| **Saat Hakem Şeridi #2** | `19.03.2027 – 27.03.2027` | Satürn-PD → Merkür-PD geçiş şeridi |
| **Merkür-PD & Nisan A/B/C** | `27.03.2027 10:56 → 05.06.2027 10:02` | Rol/gelir, Nisan 1–15 A/B/C ve puansız Kakshya alt kaydı |
| **Saat Hakem Şeridi #3** | `28.05.2027 – 05.06.2027` | Merkür-PD kapanış şeridi |
| **Saat Hakem Şeridi #4** | `12.10.2027 – 20.10.2027` | Ay-AD → Mars-AD geçiş şeridi |
| **Mars-AD (Test #2)** | `20.10.2027 04:16 → 25.09.2028` | Ortak konut değişimi / belgeli süreç izin penceresi |

---

## Bütünlük Doğrulama (SHA-256)

Herhangi bir dosya değişikliğinden sonra tüm dondurulmuş dosyaların bozulmadığını doğrulamak için:

```bash
python scripts/verify_manifest.py
```

### Önerilen Git İş Akışı (Anti-Overfitting)

1. **Dondurulmuş dosyaları değiştirme:** `docs/01-data/` ve `docs/02-rules-and-history/` altındaki dosyalara geriye dönük düzenleme yapılmaz; düzeltme ve yeni gözlemler yalnızca `docs/03-live-tracking/aste-takip.md` sonuna yeni tarihli `## Ek (GG.AA.YYYY)` bloğu olarak eklenir.
2. **Ön kayıtları etiketle (Tag):** Önemli bir pencere açılmadan önce (örneğin `11.01.2027` öncesi) son durumu tag'le:
   ```bash
   git tag -a v1.1-pre-2027-saturn-pd -m "Pre-registration freeze before 11.01.2027 Saturn-PD"
   git push origin --tags
   ```
3. **Manifest güncellemesi:** `aste-takip.md` veya paketlere yeni bir ek işlendiğinde `manifest.txt` SHA-256 değerleri güncellenir ve `verify_manifest.py` yeşil (13/13) yanmadan commit atılmaz.
4. **Olay kaydı için GitHub Issues:** Yeni bir olay gerçekleştiğinde `.github/ISSUE_TEMPLATE/event_log.md` şablonuyla Issue açmak, olayın bildirildiği tarihi değiştirilemez şekilde sabitler.
