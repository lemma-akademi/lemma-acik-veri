# ODSGM doğru cevap dağılımlarını geri kazanma yöntemi

## Kapsam ve karar kuralı

Bu belge 2018-2022 LGS matematik, Türkçe ve Fen Bilimleri grafiklerinin sayısallaştırılmasını yeniden üretilebilir biçimde kaydeder. CSV'deki `deger`, grafikte basılı iki ondalıklı etiket varsa etikettir; etiket yoksa vektör geri kazanımıdır. Vektör ölçümü etiketli grafiklerde bağımsız sağlamadır. Her grafik için 21 çubuk bulunması, birim ve popülasyonun rapor metninden doğrulanması ve en az bir V1 §4 sağlamasının geçmesi zorunludur. Bir grafiğin tamamı bu kapılardan geçmezse o grafiğe ait hiçbir satır CSV'ye yazılmaz.

### A01/A11 için karşılaştırma sınırı

Aşağıdaki ayrım **matematik serisi** içindir. Türkçe/Fen halkası eklendikten sonra ana CSV'de 2018 Fen'e ait `birim=sayi` satırları da vardır; bu durum 2018 matematiğin hâlâ ayrı dosyada olduğu gerçeğini değiştirmez. Her kullanımda `alt_test + populasyon + birim + rapor_dosyasi` birlikte filtrelenmelidir.

| Popülasyon | Karşılaştırılabilir yıllar |
|---|---|
| `yerlesen` | 2018 (`8,80` · `birim=sayi` · **AYRI DOSYA**) · 2020 (`9,36`) · 2021 (`7,56`) |
| `sinava_giren` | 2019 (`5,09`) · 2022 (`4,74`) |

**Tek bir yıl-yıl serisi çizilemez; iki ayrı seri vardır ve 2018 farklı birimdedir.** 2018 matematik dağılımı bu dosyada değil, `lgs-2018-matematik-dogru-dagilimi.csv` içindedir. Sayfa yazarı üç ayrımı birlikte korumalıdır: dosya, birim ve popülasyon.

### 2018 veri ve yayım kararı

- 2018 Fen bloğu ana `odsgm-dagilimlar.csv` dosyasındadır. 2018 matematik bloğu ayrı ve salt okunur `lgs-2018-matematik-dogru-dagilimi.csv` dosyasındadır. İkisi de aynı yöntemle üretilmiştir: basılı çubuk etiketi yoktur ve değerler saf vektör geri kazanımıdır. Dosya ayrımı tarihseldir; güven farkı değildir.
- 2018 Türkçe bloğu üretilemedi: vektör ortalaması `17,22`, raporun yazdığı ortalama `17,31`, sapma `0,09 > 0,05` eşiğidir. CSV'ye alınmadı. A04'te gerekirse yalnız raporun kendi yayımladığı `17,31` ortalaması kullanılır; dağılım kullanılmaz.
- **YAYIM KURALI:** 2018 bloklarından gelen her sayı, yayımlanan cümlede **“Lemma'nın grafik okumasıyla türetilmiştir”** ibaresiyle geçer. Bu ibare olmadan 2018 sayısı sayfaya yazılamaz.

Yüzde dağılımlarında basılı etiketler iki ondalığa yuvarlandığı için toplamın tam `100,00` olması beklenmez. İstatistikler CSV'ye yazılan değerlerden, ağırlıkların toplamına bölünerek hesaplanır:

- Ortalama: `sum(dogru_sayisi * deger) / sum(deger)`
- Standart sapma: dağılım ağırlıklı anakütle standart sapması
- Mod: en büyük basılı yüzdeye sahip doğru cevap sayısı

## Araç ve kalibrasyon

Araç: `yayin/veri/grafik_geri_kazan.py`. Çubuk genişliği için sonradan eklenen `gen_min gen_max` argümanları her PDF'de yeniden belirlenir; bir yılın bandı başka yıla taşınmaz. Ondalıklı yüzdeler için son argüman `2` kullanılır. 2022 Türkçe grafiğinde aynı 21 dikdörtgen iki çizim katmanında yinelendiği için araç, dört köşe koordinatı aynı olan dikdörtgenleri tekilleştirir; bu değişiklikten sonra 2018 regresyonu değişmeden geçmiştir.

Kalibrasyon iki yatay kılavuz çizgisinden yapılır. `y` PDF koordinatı, `v` eksen değeridir:

`birim = (v2 - v1) / (y1 - y2)`

`taban_y = y1 + v1 / birim`

Çubuk değeri `round((taban_y - cubuk_y0) * birim, 2)` olarak geri kazanılır.

## Kaynak, popülasyon ve eksen kanıtları

### 2019

- Kaynak: `24094730_2019_Ortaogretim_Kurumlarina_Iliskin_Merkezi_Sinav.pdf`, PDF s.24, Grafik 7.
- Popülasyon: `sinava_giren`. PDF s.11'de raporun “2019 Merkezi Sınava katılan öğrencilerin performansları”nı incelediği ve sınava `1.029.555` öğrencinin katıldığı yazıyor.
- Eksen: “Yüzde (%)”; birim `yuzde`.
- Çubuk aralığı: `x=100-510`; genişlik bandı `18,9-19,6 pt`.
- Kalibrasyon: `y=715,9247 -> 2`, `y=581,4247 -> 16`; `birim=0,10409 yüzde/pt`, `taban_y=735,14`.
- Vektör özeti: toplam `99,72`, ortalama `5,07`, mod `3`, SS `4,24`.
- Basılı etiket özeti: toplam `99,99`, ortalama `5,0886 -> 5,09`, mod `3`, SS `4,2576 -> 4,26`.
- Metin sağlaması: Tablo 4 “Matematik · 20 · 5,09 · 4,24”. İki ondalıklı basılı etiketlerden hesaplanan SS ile tablodaki SS arasındaki `0,02` fark etiket yuvarlamasından gelir; vektör SS'si tabloyla `4,24` olarak örtüşür.
- En büyük etiket-vektör farkı: `0,04`; sonuç `TUTTU`.

### 2020

- Kaynak: `10084528_No14_LGS_2020_Merkezi_Sinavla_Yerlesen_Ogrencilerin_Performansi.pdf`, PDF s.19, Grafik 2.
- Başlık: “Liselere Geçiş Sistemi (LGS) Merkezi Sınavla Yerleşen Öğrencilerin Performansı 2020”. PDF s.10'da bu raporda merkezi sınavla yerleşen öğrencilerin sınav performanslarının incelendiği yazıyor; popülasyon `yerlesen`.
- Eksen: “Öğrenci Yüzdesi (%)”; birim `yuzde`.
- Çubuk aralığı: `x=100-525`; genişlik bandı `19,1-20,1 pt`.
- Kalibrasyon: `y=482,643 -> 1`, `y=313,043 -> 10`; `birim=0,05307 yüzde/pt`, `taban_y=501,49`.
- Vektör özeti: toplam `99,78`, ortalama `9,36`, mod `9`, SS `4,42`.
- Basılı etiket özeti: toplam `99,98`, ortalama `9,3627 -> 9,36`, mod `9`, SS `4,4218 -> 4,42`.
- Metin sağlaması: ortalama `9,36`, mod `9`, SS `4,42`.
- En büyük etiket-vektör farkı: `0,03`; sonuç `TUTTU`.

### 2021

- Kaynak: `No_17-LGS_2021-merkezi_yerlestirme_211730.pdf`, PDF s.19, Grafik 2.
- Başlık: “Liselere Geçiş Sistemi (LGS) Merkezi Sınavla Yerleşen Öğrencilerin Performansı 2021”. PDF s.10'da bu raporda merkezi sınavla yerleşen öğrencilerin sınav performanslarının incelendiği yazıyor; popülasyon `yerlesen`.
- Eksen: “Öğrenci Yüzdesi (%)”; birim `yuzde`.
- Çubuk aralığı: `x=98-523`; genişlik bandı `19,9-21,1 pt`.
- Kalibrasyon: `y=470,739 -> 1`, `y=289,739 -> 9`; `birim=0,04420 yüzde/pt`, `taban_y=493,36`.
- Vektör özeti: toplam `99,76`, ortalama `7,55`, mod yuvarlama eşitliği nedeniyle `5`, SS `4,55`.
- Basılı etiket özeti: toplam `100,02`, ortalama `7,5641 -> 7,56`, mod `6`, SS `4,5631 -> 4,56`.
- Metin sağlaması: ortalama `7,56`, SS `4,56`; basılı etiketlerin tepe değeri `6`.
- En büyük etiket-vektör farkı: `0,03`; sonuç `TUTTU`.
- Kapsam notu: rapor PDF s.11'de “tercihleri neticesinde yerleştirilmiştir” bağlamında `168.924`, PDF s.27'de “ilk yerleştirme sonuçlarına göre” bağlamında `168.294` veriyor. Bunlar nihai yerleştirme ile ilk yerleştirme gibi iki farklı ölçü olabilir; kaynak hatası veya rakam transpozisyonu olduğu söylenemez. Popülasyon türü iki yerde de `yerlesen` ve CSV'de kişi sayısı alanı bulunmadığı için iki sayı da CSV'ye alınmadı.

### 2022

- Kaynak: `2022_LGS_rapor.pdf`, PDF s.30, Grafik 6.
- Başlık: “Ortaöğretim Kurumlarına İlişkin Merkezi Sınav 2022”. PDF s.10'da çalışmanın 2022 Merkezi Sınavını incelediği, `1.031.799` öğrencinin sınava katıldığı ve performans için alt test doğru cevap dağılımlarının kullanıldığı yazıyor. PDF s.20 ayrıca bölümün “2022 Merkezi Sınava katılan öğrencilerin” dağılımlarını analiz ettiğini söylüyor; popülasyon `sinava_giren`.
- Eksen: “Öğrenci Yüzdesi (%)”; birim `yuzde`.
- Çubuk aralığı: `x=88-392`; genişlik bandı `13,9-14,6 pt`.
- Kalibrasyon: `y=527,805 -> 2`, `y=392,305 -> 16`; `birim=0,10332 yüzde/pt`, `taban_y=547,16`.
- Vektör özeti: toplam `100,06`, ortalama `4,76`, mod `2`, SS `4,28`.
- Basılı etiket özeti: toplam `100,02`, ortalama `4,7443 -> 4,74`, mod `2`, SS `4,2602 -> 4,26`.
- Metin sağlaması: PDF s.30 ortalama `4,74`, ortanca `3`, tepe değeri `2`; PDF s.21 Tablo 4 ortalama `4,74`, SS `4,26`.
- En büyük etiket-vektör farkı: `0,04`; sonuç `TUTTU`.

## Çubuk çubuk bağımsız sağlama

`B` grafikte basılı etiketi, `V` vektör geometrisinden geri kazanılan değeri gösterir.

| Doğru | 2019 B | 2019 V | 2020 B | 2020 V | 2021 B | 2021 V | 2022 B | 2022 V |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 6,98 | 7,00 | 0,55 | 0,53 | 3,79 | 3,78 | 8,21 | 8,20 |
| 1 | 9,61 | 9,60 | 1,99 | 1,98 | 4,73 | 4,71 | 13,91 | 13,88 |
| 2 | 12,79 | 12,77 | 3,12 | 3,12 | 6,13 | 6,13 | 14,77 | 14,76 |
| 3 | 13,87 | 13,87 | 4,34 | 4,31 | 7,09 | 7,10 | 13,29 | 13,26 |
| 4 | 12,85 | 12,83 | 5,36 | 5,33 | 7,47 | 7,45 | 11,01 | 10,99 |
| 5 | 10,52 | 10,54 | 6,30 | 6,31 | 7,71 | 7,72 | 8,44 | 8,46 |
| 6 | 7,90 | 7,88 | 6,97 | 6,94 | 7,72 | 7,72 | 6,20 | 6,18 |
| 7 | 5,47 | 5,43 | 7,49 | 7,50 | 7,67 | 7,67 | 4,43 | 4,43 |
| 8 | 3,79 | 3,77 | 7,83 | 7,83 | 7,43 | 7,41 | 3,28 | 3,29 |
| 9 | 2,74 | 2,73 | 7,96 | 7,96 | 7,19 | 7,19 | 2,62 | 2,62 |
| 10 | 2,11 | 2,10 | 7,85 | 7,83 | 6,63 | 6,61 | 2,22 | 2,21 |
| 11 | 1,77 | 1,74 | 7,63 | 7,62 | 5,89 | 5,86 | 1,97 | 2,00 |
| 12 | 1,53 | 1,53 | 7,06 | 7,07 | 4,99 | 4,98 | 1,80 | 1,79 |
| 13 | 1,39 | 1,38 | 6,29 | 6,26 | 4,17 | 4,14 | 1,62 | 1,64 |
| 14 | 1,26 | 1,22 | 5,34 | 5,33 | 3,32 | 3,30 | 1,46 | 1,48 |
| 15 | 1,17 | 1,17 | 4,39 | 4,40 | 2,52 | 2,50 | 1,29 | 1,33 |
| 16 | 1,06 | 1,06 | 3,47 | 3,46 | 1,94 | 1,93 | 1,13 | 1,12 |
| 17 | 0,96 | 0,96 | 2,53 | 2,53 | 1,49 | 1,49 | 0,96 | 0,97 |
| 18 | 0,88 | 0,85 | 1,88 | 1,85 | 1,10 | 1,09 | 0,76 | 0,76 |
| 19 | 0,77 | 0,75 | 1,14 | 1,13 | 0,72 | 0,69 | 0,47 | 0,50 |
| 20 | 0,57 | 0,54 | 0,49 | 0,49 | 0,32 | 0,29 | 0,18 | 0,19 |

## 2018 regresyon koruması

Genişlik argümanı eklenmiş aracın eski varsayılanları (`8-10 pt`, tam sayı) korunmuştur. 2018 matematik testi:

```text
cubuk sayisi: 21 / TOPLAM 124915 | ORTALAMA 8.79 | MOD 9 | SS 3.43
```

Sonuç değişmemiştir.

## Türkçe ve Fen Bilimleri halkası

### Sayfa, popülasyon ve eksen kanıtı

| Yıl | Alt test | PDF s. | Rapordaki kapsam cümlesi | Popülasyon | Eksen/birim |
|---:|---|---:|---|---|---|
| 2018 | Türkçe | 25 | “2018 Merkezi Sınavında merkezi yerleştirme ile yerleşen öğrencilerin...” | `yerlesen` | Öğrenci Sayısı / `sayi` |
| 2018 | Fen | 26 | Rapor başlığı “Merkezi Sınavla Yerleşen Öğrencilerin Performansı”; bölüm girişi PDF s.25 | `yerlesen` | Öğrenci Sayısı / `sayi` |
| 2019 | Türkçe | 22 | “Merkezi sınava katılan öğrencilerin Türkçe alt testindeki...” | `sinava_giren` | Yüzde (%) / `yuzde` |
| 2019 | Fen | 25 | “Merkezi Sınava katılan öğrencilerin Fen Bilimleri alt testindeki...” | `sinava_giren` | Yüzde (%) / `yuzde` |
| 2020 | Türkçe | 18 | “merkezi sınav puanıyla yerleşen öğrencilerin Türkçe alt testindeki...” | `yerlesen` | Öğrenci Yüzdesi (%) / `yuzde` |
| 2020 | Fen | 20 | “merkezi sınav puanıyla yerleşen öğrencilerin bu alt testteki...” | `yerlesen` | Öğrenci Yüzdesi (%) / `yuzde` |
| 2021 | Türkçe | 18 | “2021 Merkezi Sınav sonuçlarına göre yerleşen öğrencilerin...” | `yerlesen` | Öğrenci Yüzdesi (%) / `yuzde` |
| 2021 | Fen | 20 | “Merkezi sınav puanıyla yerleşen öğrencilerin bu alt testteki...” | `yerlesen` | Öğrenci Yüzdesi (%) / `yuzde` |
| 2022 | Türkçe | 26 | “Merkezi sınava katılan öğrencilerin Türkçe alt testindeki...” | `sinava_giren` | Öğrenci Yüzdesi (%) / `yuzde` |
| 2022 | Fen | 31 | “Merkezi Sınava katılan öğrencilerin Fen Bilimleri alt testindeki...” | `sinava_giren` | Öğrenci Yüzdesi (%) / `yuzde` |

### Her grafik için bağımsız geometri ve kalibrasyon

Kalibrasyon noktalarının ilki tabana yakın, ikincisi üst kılavuz çizgisidir. Bantlar her grafik sayfasında yeniden ölçülmüştür; aynı tasarıma sahip yıllarda sayıların yakın çıkması aktarım yapıldığı anlamına gelmez.

| Yıl | Alt test | x aralığı | Genişlik bandı | Kalibrasyon `(y -> değer)` | Etiket | Vektör sonucu |
|---:|---|---|---|---|---|---|
| 2018 | Türkçe | 95-290 | 8,9-9,1 pt | `464,378 -> 0`; `317,378 -> 30.000` | yok | 21 çubuk · toplam 125.711 · ort. 17,22 · mod 19 · SS 2,79 |
| 2018 | Fen | 95-290 | 8,9-10,1 pt | `299,213 -> 2.000`; `181,213 -> 18.000` | yok | 21 çubuk · toplam 125.527 · ort. 14,4504 · mod 16 · SS 3,0969 |
| 2019 | Türkçe | 100-510 | 18,9-19,6 pt | `609,093 -> 0`; `455,093 -> 10` | 21/21 | toplam 99,87 · ort. 11,75 · mod 17 · SS 5,15 · maks. fark 0,03 |
| 2019 | Fen | 98-508 | 18,9-19,6 pt | `432,907 -> 0`; `278,907 -> 10` | 21/21 | toplam 100,19 · ort. 9,95 · mod 6 · SS 4,74 · maks. fark 0,02 |
| 2020 | Türkçe | 99-522 | 19,1-20,1 pt | `606,527 -> 0`; `417,727 -> 18` | 21/21 | toplam 99,94 · ort. 15,30 · mod 17 · SS 3,28 · maks. fark 0,07 |
| 2020 | Fen | 100-522 | 19,1-20,1 pt | `436,498 -> 0`; `247,698 -> 22` | 21/21 | toplam 100,58 · ort. 16,42 · mod 19 · SS 3,63 · maks. fark 0,07 |
| 2021 | Türkçe | 98-520 | 19,9-20,1 pt | `614,009 -> 0`; `411,009 -> 16` | 21/21 | toplam 100,26 · ort. 14,86 · mod 17 · SS 3,88 · maks. fark 0,06 |
| 2021 | Fen | 101-524 | 18,9-20,1 pt | `444,530 -> 0`; `241,530 -> 14` | 21/21 | toplam 99,86 · ort. 13,99 · mod 17 · SS 4,33 · maks. fark 0,05 |
| 2022 | Türkçe | 88-390 | 13,9-14,6 pt | `557,373 -> 0`; `402,873 -> 10` | 21/21 | toplam 99,77 · ort. 9,22 · mod 6 · SS 4,61 · maks. fark 0,03 |
| 2022 | Fen | 85-390 | 13,9-14,6 pt | `546,834 -> 0`; `392,334 -> 9` | 21/21 | toplam 100,28 · ort. 9,50 · mod 6 · SS 5,03 · maks. fark 0,03 |

Vektör özetleri yalnızca geometri çıktısıdır. CSV istatistikleri aşağıdaki basılı etiketlerden yeniden hesaplanmıştır; bu nedenle yüzde toplamları ve ortalamalar yukarıdaki vektör özetlerinden küçük ölçüde ayrılabilir.

### CSV değerleri ve sağlama kararı

| Yıl | Alt test | CSV kaynağı | CSV toplamı | CSV ortalaması | Metin ort. | Sapma | Mod | CSV SS | Karar |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|
| 2018 | Türkçe | vektör | — | 17,22 | 17,31 | 0,09 | 19 | 2,79 | `TUTMADI`; 21 satır yazılmadı |
| 2018 | Fen | vektör | 125.527 | 14,4504 | 14,47 | 0,0196 | 16 | 3,0969 | `TUTTU` |
| 2019 | Türkçe | basılı etiket | 99,99 | 11,7493 | 11,75 | 0,0007 | 17 | 5,1482 | `TUTTU` |
| 2019 | Fen | basılı etiket | 99,99 | 9,9546 | 9,97 | 0,0154 | 6 | 4,7394 | `TUTTU` |
| 2020 | Türkçe | basılı etiket | 99,99 | 15,3160 | 15,32 | 0,0040 | 17 | 3,2382 | `TUTTU` |
| 2020 | Fen | basılı etiket | 100,00 | 16,4736 | 16,47 | 0,0036 | 19 | 3,5504 | `TUTTU` |
| 2021 | Türkçe | basılı etiket | 99,99 | 14,8622 | 14,86 | 0,0022 | 17 | 3,8754 | `TUTTU` |
| 2021 | Fen | basılı etiket | 99,97 | 13,9685 | 13,97 | 0,0015 | 17 | 4,3622 | `TUTTU` |
| 2022 | Türkçe | basılı etiket | 99,99 | 9,2237 | 9,22 | 0,0037 | 6 | 4,6143 | `TUTTU` |
| 2022 | Fen | basılı etiket | 100,00 | 9,4997 | 9,50 | 0,0003 | 6 | 5,0256 | `TUTTU` |

2020 Türkçe/Fen ve 2021 Türkçe çubukları 0,8-1 pt adımlarla çizildiği için çok küçük farklı yüzdeler aynı vektör yüksekliğine düşer. Bu üç grafikte çubuk başına en büyük fark `0,05` sınırını sırasıyla `0,02`, `0,02` ve `0,01` aşar. Buna karşılık 21 basılı etiket eksiksizdir; etiket dağılımından hesaplanan ortalamanın rapor ortalamasından farkı sırasıyla `0,0040`, `0,0036` ve `0,0022` olduğu için V1 §4'ün metin-ortalama sağlaması geçer. `deger` alanında basılı etiket kullanılmış, kuantalama sınırı `not` alanına yazılmıştır.

2018 Türkçe'de basılı çubuk etiketi yoktur. Gerçek eksen çizgilerinden yapılan en doğrudan kalibrasyon 21 çubuk ve doğru mod olan `19`u bulsa da ortalama `17,22`, rapor metni `17,31`dir; `0,09` fark izin verilen `0,05`i aşar. Bu nedenle `saglama=TUTMADI` kabul edilmiş ve grafiğin hiçbir satırı CSV'ye yazılmamıştır.

## Sütun sözlüğü (2026-09-08 eklendi — HAT B düzeltme turu)

Bu bölüm bağlayıcıdır: `odsgm-dagilimlar.csv`'ye yazan her parti bu tanımlara uyar.

- **`yil`** — daima **veri yılıdır**: grafiğin ait olduğu sınav yılı, raporun yayım yılı değil. Bu dosyada ikisi her satırda aynıdır (ör. 2022 grafiği `2022_LGS_rapor.pdf` içindedir); rapor yılı ayrıca `rapor_dosyasi` adının içindedir.
- **`rapor_dosyasi`** — bu dosyada `odsgm-tablolar.csv`'den farklı olarak anonim etiket değil, **kaynak PDF'in gerçek dosya adıdır** (ör. `24094730_2019_Ortaogretim_Kurumlarina_Iliskin_Merkezi_Sinav.pdf`; klasör: `LGS\ODGSM rapor\`).
- **`pdf_sayfa`** — daima **fiziksel** sayfadır (PDF görüntüleyicideki sıra), basılı sayfa değildir, tek tam sayıdır. Bu dosyanın tüm satırları baştan fiziksel yazılmıştır ve doğrudur (denetim Tur 1'de 2019 matematik için fiziksel s.24 doğrulandı). `odsgm-tablolar.csv`'deki 2018/2019 basılı-sayfa karışıklığı bu dosyada yoktur; orada 2026-09-08'de düzeltilmiştir (fiziksel = basılı + 2).
- **`alt_test`** — grafiğin ait olduğu alt test: `matematik` (84) · `turkce` (84) · `fen` (105).
- **`populasyon`** — grafiğin analiz grubu: `sinava_giren` (126) · `yerlesen` (147). İki grup ayrı serilerdir; karşılaştırma sınırı için bkz. "A01/A11 için karşılaştırma sınırı".
- **`birim`** — `deger`in ölçeği, **kaynağın kendi ifadesiyle**: `yuzde` (252 satır — "Yüzde (%)"/"Öğrenci Yüzdesi (%)" eksenli grafikler) · `sayi` (21 satır — 2018 Fen, "Öğrenci Sayısı" eksenli). Farklı birimli satırlar birbiriyle karşılaştırılamaz; `puan`, `dogru_sayisi`, `kisi`, `yuzde` aynı şey değildir.
- **`dogru_sayisi`** — grafiğin x ekseni anahtarı: o kovandaki doğru cevap sayısı (0-20). Birim değil, kovanın hangi doğru sayısına ait olduğudur; `deger` bu kovanın `birim` cinsinden büyüklüğüdür.
- **`deger`** — kovaya yazılan değer: basılı etiket varsa etiket, yoksa vektör geri kazanımı (hangisi olduğu `not` alanındadır).
- **`metinde_ortalama`** — rapor metninin aynı grafik için yazdığı ortalama (bağımsız kontrol değeri).
- **`geri_kazanim_ortalama`** — CSV'ye yazılan değerlerden hesaplanan ortalama.
- **`sapma`** — `metinde_ortalama` ile `geri_kazanim_ortalama` arasındaki mutlak fark; kabul eşiği `0,05`.
- **`saglama`** — `TUTTU` / `TUTMADI`. Bu CSV'de yalnız `TUTTU` satırları vardır (273/273); `TUTMADI` grafiğinin (2018 Türkçe) hiçbir satırı yazılmamıştır.
- **`not`** — biçim ve sınır notları (ör. `basili_etiket|vektor_maks_fark=0.04`).

Not: `soru_N` anahtarları bu dosyada **yoktur**; yalnız `odsgm-tablolar.csv`'de geçer ve basılı soru numarası değil, Lemma sıra sayacıdır (basılı numara = `soru_N` + 9 — ayrıntı o dosyanın sütun sözlüğünde).
