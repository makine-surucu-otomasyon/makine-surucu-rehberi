# Makine Sürücü Rehberi

Endüstriyel makine sürücüleri hakkında teknik bilgiler, parametre tabloları ve uygulama örnekleri.

**Canlı Site:** [makine-surucu-otomasyon.github.io/makine-surucu-rehberi](https://makine-surucu-otomasyon.github.io/makine-surucu-rehberi)

---

## İçindekiler

- [Frekans İnvertörleri (VFD)](#frekans-invertörleri)
- [Servo Sürücüler](#servo-sürücüler)
- [Step Motor Sürücüler](#step-motor-sürücüler)
- [Ortak Parametre Tabloları](#parametre-tabloları)
- [Hata Kodları ve Çözümleri](#hata-kodları)
- [Kablo ve Bağlantı Şemaları](#bağlantı-şemaları)
- [Marka Karşılaştırması](#marka-karşılaştırması)

---

## Frekans İnvertörleri

Frekans invertörü (VFD — Variable Frequency Drive), AC motorların devir sayısını kontrol etmek için kullanılan güç elektroniği cihazıdır.

### Temel Parametreler

| Parametre No | Açıklama | Varsayılan | Önerilen Aralık |
|---|---|---|---|
| P00.00 | Kontrol modu seçimi | 0 | 0=V/f, 1=Vektör |
| P00.01 | Çalıştırma komutu kaynağı | 0 | 0=Tuş takımı, 1=Terminal |
| P00.02 | Frekans ayar kaynağı | 0 | 0=Dijital, 1=AI1 analog |
| P00.03 | Maksimum frekans | 50.00 Hz | 50–60 Hz |
| P00.04 | Üst frekans limiti | 50.00 Hz | Yük tipine göre |
| P00.05 | Alt frekans limiti | 0.00 Hz | 5–10 Hz önerilir |
| P01.00 | Hızlanma süresi 1 | 10.0 s | 5–30 s |
| P01.01 | Yavaşlama süresi 1 | 10.0 s | 5–30 s |
| P01.08 | Başlangıç frekansı | 0.50 Hz | 0.5–2.0 Hz |
| P02.00 | Motor rated gücü | — | Namplaketten girin |
| P02.01 | Motor rated gerilimi | 380 V | Namplaketten girin |
| P02.02 | Motor rated akımı | — | Namplaketten girin |
| P02.03 | Motor rated devri | 1500 rpm | Namplaketten girin |
| P02.04 | Motor rated frekansı | 50 Hz | Namplaketten girin |

### Popüler Markalar

| Marka | Seri | Güç Aralığı | Özellik |
|---|---|---|---|
| Siemens | SINAMICS G120 | 0.37–250 kW | Profinet, Safety |
| ABB | ACS880 | 0.75–5600 kW | Vektör kontrol |
| Danfoss | FC302 | 0.37–1400 kW | Enerji tasarrufu |
| Schneider | Altivar ATV320 | 0.18–15 kW | Kompakt |
| Delta | C2000 | 0.75–355 kW | Çok fonksiyonlu |
| INVT | GD20 | 0.4–132 kW | Ekonomik |
| Yaskawa | GA800 | 0.4–355 kW | Yüksek performans |
| Mitsubishi | FR-A800 | 0.4–500 kW | Vektör + PM |

### Tipik Bağlantı Şeması

```
Şebeke (3 faz) ─── Sigorta ─── Kontaktör ─── VFD ─── Motor
                                                 |
                               PLC/HMI ──── Kontrol Terminalleri
```

---

## Servo Sürücüler

Servo sistemler, konum, hız ve moment kontrolü gerektiren uygulamalarda kullanılır.

### Temel Servo Parametreleri

| Grup | Parametre | Açıklama |
|---|---|---|
| Temel | Pn000 | Kontrol modu (0=Moment, 1=Hız, 2=Konum) |
| Hız | Pn100 | Hız döngüsü kazancı (100–500) |
| Hız | Pn101 | Integral zaman sabiti |
| Konum | Pn102 | Konum döngüsü kazancı |
| Motor | Pn010 | Encoder çözünürlüğü (ppr) |
| Koruma | Pn500 | Aşırı yük koruması |

### Encoder Türleri

| Tür | Çözünürlük | Kullanım |
|---|---|---|
| Incremental | 2500–10000 ppr | Genel amaçlı |
| Absolut (Tekli Tur) | 17–24 bit | Hassas konum |
| Absolut (Çok Tur) | 24+16 bit | Referans gerektirmez |

---

## Step Motor Sürücüler

Step motorlar adım adım hareket eden, açık döngü kontrol sistemlerinde kullanılan motorlardır.

### Adım Modu Tablosu

| Mod | Adım/Devir | Çözünürlük | Titreşim |
|---|---|---|---|
| Tam adım | 200 | 1.8°/adım | Yüksek |
| Yarım adım | 400 | 0.9°/adım | Orta |
| 1/4 mikro | 800 | 0.45°/adım | Düşük |
| 1/8 mikro | 1600 | 0.225°/adım | Çok düşük |
| 1/16 mikro | 3200 | 0.1125°/adım | Minimum |
| 1/32 mikro | 6400 | 0.05625°/adım | Minimum |

### Popüler Sürücüler

| Marka | Model | Akım | Voltaj | Özellik |
|---|---|---|---|---|
| Leadshine | DM542 | 1–4.2 A | 20–50 VDC | Ekonomik, yaygın |
| Leadshine | DM860H | 2–7.2 A | 24–80 VDC | Yüksek güç |
| Gecko | G213V | 0–7 A | 18–80 VDC | CNC |
| TB6600 | TB6600 | 0.5–4 A | 9–42 VDC | Ucuz, hobi |
| DQ542MA | DQ542MA | 1–4.2 A | 20–50 VDC | Orta seviye |

---

## Parametre Tabloları

### VFD Hata Kodları (Genel)

| Kod | Hata | Olası Neden | Çözüm |
|---|---|---|---|
| OC1 | Hızlanmada aşırı akım | Hızlanma süresi kısa | P01.00 artır |
| OC2 | Yavaşlamada aşırı akım | Yavaşlama süresi kısa | P01.01 artır |
| OC3 | Sabit hızda aşırı akım | Yük çok ağır | Yükü azalt |
| OV1 | Hızlanmada aşırı gerilim | Şebeke dalgalanması | Reaktör ekle |
| OV2 | Yavaşlamada aşırı gerilim | Fren direnci gerekli | Fren direnci ekle |
| UV  | Düşük gerilim | Şebeke problemi | Şebeke kontrol et |
| OH1 | Aşırı ısınma | Fan arızası, soğutma yetersiz | Temizle/fan değiştir |
| OL1 | Motor aşırı yük | Motor boyutu küçük | Boyut artır |
| OL2 | Sürücü aşırı yük | Yük ağır | Sürücü boyutu artır |
| GF  | Toprak kaçağı | Kablo izolasyon hatası | Kablo kontrol et |
| EF  | Harici arıza | DI terminale sinyal geldi | Terminal kontrol et |

---

## Bağlantı Şemaları

### 3 Fazlı VFD Temel Bağlantı

```
L1 ──┐
L2 ──┤─── VFD ───┐─── U ─── Motor faz 1
L3 ──┘           ├─── V ─── Motor faz 2
                 └─── W ─── Motor faz 3
                 
Kontrol:
+24V ─── DI1 (İleri)
+24V ─── DI2 (Geri)  
+24V ─── DI3 (Hız 1)
GND  ─── COM
AI1  ─── Potansiyometre (0-10V)
```

---

## Marka Karşılaştırması

### VFD Marka Karşılaştırması

| Kriter | Siemens | ABB | Danfoss | Delta | INVT |
|---|---|---|---|---|---|
| Fiyat | Yüksek | Yüksek | Yüksek | Orta | Düşük |
| Teknik destek | Mükemmel | Mükemmel | İyi | İyi | Orta |
| Yedek parça | Kolay | Kolay | Kolay | Kolay | Zor |
| Parametre kolaylığı | İyi | Orta | İyi | İyi | Orta |
| Enerji verimi | A+++ | A+++ | A+++ | A++ | A+ |
| Profibus/Profinet | Evet | Evet | Evet | Evet | Bazı modeller |

---

## Katkıda Bulunun

Eksik parametre, hata kodu veya şema eklemek için:

1. Bu repoyu fork'layın
2. Değişikliklerinizi yapın
3. Pull request gönderin

Sorularınız için [Issue açın](https://github.com/makine-surucu-otomasyon/makine-surucu-rehberi/issues).

---

## İletişim

GitHub: [makine-surucu-otomasyon](https://github.com/makine-surucu-otomasyon)
Site: [makine-surucu-otomasyon.github.io](https://makine-surucu-otomasyon.github.io/makine-surucu-rehberi)

---

Lisans: MIT
