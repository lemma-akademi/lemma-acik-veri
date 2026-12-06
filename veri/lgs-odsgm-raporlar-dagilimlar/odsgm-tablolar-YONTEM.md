# ÖDSGM tabloları — yöntem notu

## Kapsam

Bu teslimde 2018-2026 merkezî sınav raporları, 2019/2020/2021/2025/2026 yerleştirme raporları ve ÖDSGM 2019 Matematik Araştırması'nın tablo ve paragraf verileri bulunur. Grafiklerden değer geri kazanılmadı; yalnız PyMuPDF `page.get_text("text")` ile görülen metin ve tablolar yazıldı. 2018 kaynak metni 44 sayfa/87.114 karakterdir; taranan tüm raporların karakter/sayfa oranı V2 emrindeki 40 eşiğinin üstündedir.

`rapor_dosyasi` kaynak PDF'nin iç adını değil, sabit anonim rapor etiketini taşır. `pdf_sayfa` PDF görüntüleyicideki fiziksel sayfadır.

## Popülasyon

2018 raporunun ana grubu merkezî yerleştirmeyle yerleşenlerdir; yerleşme, okul türü ve geçiş satırları `yerlesen`dir. Başvuru, katılım, süre ve madde analizi satırları `sinava_giren`dir. 2019 raporu kendi girişinde sınava katılan öğrencileri incelediğini yazar; ilgili satırlar `sinava_giren`dir. İlk teslimde tekil analiz grubu açıkça ayrışmadığı için 25 satır `TEYİT GEREKLİ` bırakılmıştır: 2018 Tablo 5'in beş genel ayırt edicilik ölçütü, 2018 Tablo 11'in 18 OBP simülasyon satırı, metindeki bir 2018 OBP katsayısı ve 2019 Tablo 6'daki bir genel ayırt edicilik ölçütü. Bu satırlara makul görünen bir grup yakıştırılmadı. Daha sonra kaynak içi sayısal/başlık çelişkileri de aynı etiketle korundu.

**2026-09-12 düzeltmesi — 2018 Tablo 6 ve `bos_birakma` satırları.** İlk teslimde 2018 Tablo 6'nın (güçlük/ayırt edicilik/KR-20, 18 satır) ve PDF s.18'deki `bos_birakma` metin satırlarının (12 satır) tamamı `sinava_giren` etiketliydi; rapor genelinin kapsamı yerleşen öğrenciler olduğu için bu 30 satır önce `yerlesen`e çevrildi (`1e6eb49`). Ardından `bos_birakma`'ya özel bir çelişki bulundu (`DAGITIM\denetim\SON-DENETIM-BIRLESIM-20260912-v1.md` K1): bu ölçüte ait TEK yöntem cümlesi (yönetici özeti, basılı s.16/PDF s.18) oranların **"tüm öğrenciler içinde"** hesaplandığını söylerken, raporun genel kapsam cümlesi karşılaştırmalı bilgilerin **yerleşen** öğrencilerden oluşturulduğunu söyler; kaynak bu ikisini uzlaştırmaz. Bu nedenle 12 `bos_birakma` satırı `yerlesen`den `TEYİT GEREKLİ`ye çekildi (geçmiş: `sinava_giren` → `yerlesen` (11 Eylül) → `TEYİT GEREKLİ` (12 Eylül)); her satırın `not` alanı bu gerekçeyi taşır. Tablo 6'nın 18 satırı `yerlesen`de kaldı — bu ölçüye özel bir çelişki cümlesi bulunamadı. **2026-09-14 doğrulaması:** 2018 raporunun kalan 26 `sinava_giren` satırı (süre, soru_sayisi, ağırlık katsayısı, aday_sayısı, sınava_katılan_sayısı — Tablo 1/2/3/9) tek tek kontrol edildi, hepsi "başvuru, katılım, süre, madde analizi" kategorisine uyuyor; bu turda başka hatalı etiket bulunmadı. Etkilenen iki yayımlanmış sayfa (`lgs-matematik-bos-birakma-orani`, `lgs-matematik-testi-guvenirligi`, `deploy/`) metinlerinde zaten bu belirsizliği doğru anlatıyor; sayfa değişikliği gerekmedi.

## İl bazlı EK 2

2019 merkezî sınav raporunun PDF 36-38. sayfalarındaki EK 2, her il için 20 adet beşlik yüzdelik dilim ve toplam öğrenci sayısını verir. Bu üç sayfanın seçilebilir metninde il blokları ile yirmi dilim başlığı eşleştirildi; her ilin satır sırası ve 20 hücresi tek tek CSV kaydına dönüştürüldü. Toplam sütunu yeniden yazılmadı; CSV'ye yalnız 20 dilim yazıldı: 81 il × 20 dilim = 1.620 satır. `deger` yüzde değil, o dilimdeki öğrenci sayısıdır; bu nedenle `birim=kisi`, `populasyon=sinava_giren`dir.

`alt_kirilim` makine anahtarıdır: il adı Türkçe karakterleri ASCII'ye indirgenip küçük harfe çevrilir, boşluklar `_` olur; ardından yüzdelik dilim eki gelir. `gorunen_ad`, PDF'deki resmî Türkçe il adıdır. Böylece `sanliurfa` anahtarıyla `Şanlıurfa` görünür adı birbirine karıştırılmaz.

Her EK 2 satırında `pdf_sayfa=36` yazılıdır (2026-09-08 düzeltmesi): EK 2 fiziksel olarak 36-38. sayfalar arasındadır; satır başına kesin sayfa ayrıca belirlenmemiştir ve bu bilgi her satırın `not` alanında da taşınır. `pdf_sayfa` sütununun tamamı tek tam sayıdır.

## İl bazlı EK 3 (2026-09-14 eklendi)

İlk teslimde alınmamıştı. 2019 raporunun PDF 39-41. sayfalarındaki EK 3, EK 2'nin ilk dört diliminin (`%0-4,99` … `%15-19,99`) her birini 1'er puanlık 20 alt dilime böler: `0-0,99` … `18-18,99` ve son dilim `19-20`. Aynı 81 il, aynı sıra. `tablo_no=EK 3`, `kaynak_tipi=ek`, `birim=kisi`, `populasyon=sinava_giren` (raporun genel kapsamıyla aynı — EK 3 için ayrı bir çelişki cümlesi yok). `alt_kirilim` eki EK 2 ile aynı il anahtarını kullanır, ardından `_0_0_99` … `_19_20` gelir (son dilimde `_99` yoktur, kaynak başlığı da "19-20" yazar). `pdf_sayfa=39` sabittir; kesin sayfa `not` alanında aynı EK 2 kalıbıyla taşınır ("EK 3 fiziksel sayfa 39-41 arasındadır…").

1.620 satır (81 il × 20 dilim) `gectici_pdf_metin\24094730_2019_Ortaogretim_Kurumlarina_Iliskin_Merkezi_Sinav.pdf.txt` içinden PDF sayfa işaretleriyle (`===PDFSAYFA:39===` … `===PDFSAYFA:42===`) sınırlanan blok satır satır ayrıştırılarak üretildi (81/81 il eşleşti, eksik/fazla il yok). **Doğrulama:** her ilin 20 EK 3 hücresi 5'erli gruplar hâlinde toplanıp aynı ilin EK 2'deki dört 5'lik dilim değeriyle (`_0_4_99`, `_5_9_99`, `_10_14_99`, `_15_19_99`) karşılaştırıldı — 81 il × 4 grup = 324 kontrolün 324'ü birebir eşleşti, 0 uyuşmazlık. Kaynağın kendi metni de bu ilişkiyi doğrular: rapor s.29 (PDF s.31), Tablo 9.A/9.B örneğinde İstanbul'un ilk %5'lik diliminin (10.185) EK 3'teki ilk beş 1%'lik dilimin toplamıyla (2.255+2.032+1.974+2.003+1.921=10.185) aynı olduğunu gösterir. Bu nedenle "Tablo 9.B" ayrıca CSV'ye alınmadı — İstanbul satırı zaten EK 3'ün bir alt kümesidir, veri tekrarı olurdu.

## 2026 Tablo 9

2026 merkezî sınav raporunun PDF 17. sayfasındaki Tablo 9'dan 2018-2026 tam puan serisinin dokuz yılı doğrudan yazıldı. Popülasyon, o yılda sınava katılan ve tüm soruları doğru yanıtlayan öğrencilerdir. 2024 satırındaki 413 değeri kaynak dipnotuyla birlikte taşındı: ilk hesap 352 iken mahkeme kararıyla bir sorunun iptali sonrası yeniden hesaplanan değer 413'tür.

## Sağlamalar ve kaynak içi sorunlar

- 2018 sayısal bölüm 40 soru/60 dakika; 2019 ve sonrası 40 soru/80 dakikadır. Matematiğe ayrı süre atfedilmedi.
- 2018 Tablo 6'daki matematik güçlüğü 0,24; ayırt ediciliği 0,31; KR-20'si 0,65'tir.
- 2018 Tablo 8'deki ilgili toplam 28.805, Tablo 10'da 28.809 görünür. İki değerden biri düzeltilmedi; kaynak hücreleri notlarıyla korundu.
- 2018 Tablo 11'de 5.001-10.000 satırının öğrenci hücresi 47.75, aynı satırın oranı %95,50 görünür. Kaynak hücre yeniden hesaplanmadı ve çelişki notuyla tutuldu.

## Sonraki raporlar ve yerleştirme kayıtları

2020, 2021, 2022, 2025 ve 2026 merkezî sınav raporlarının seçilebilir metinli tabloları aynı şemayla işlendi. Yerleştirme raporlarında yalnız toplu öğrenci, kontenjan, tercih, doluluk, okul türü ve ortaokul-lise geçiş tabloları taşındı. 2025 ve 2026 raporlarının Tablo 4, 6 ve 7'sinde her hücre `yil_tercih_sirasi_hedef_okul_turu` ya da `yil_kaynak_ortaokul_hedef_lise_turu` anahtarıyla, sayı ve yüzde ayrı kayıt olarak yazıldı; Tablo 7 yüzdelerinin paydası hedef lise türü sütun toplamıdır. Kaynakta boş bırakılmış hücreye sıfır yakıştırılmadı. Öğrenci adı ve okul adı taşıyan ek/program listeleri CSV'ye alınmadı.

2021 için No_17 PDF 27, 26 Temmuz ilk yerleştirmesinde `168.294` öğrencinin sınavla öğrenci alan kurumlara yerleştiğini söyler. Aynı raporun PDF 14 Tablo 1'i `168.924` nihai yerleştirmeyi verir; iki kayıt bu nedenle ayrı `alt_kirilim` ve notla tutulur. No_18 PDF 20 Tablo 1, “ilk yerleştirme” başlığı altında `168.924` verdiğinden, No_17 PDF 27 ile aynı ad altındaki iki değer de `TEYİT GEREKLİ`dir; kaynak değerleri değiştirilmedi.

2025'in Tablo 7'si 2025 raporunda Yatılı Bölge Ortaokulunu ayrı satır gösterirken, 2026 raporunun aynı yıl tablosunda bu satır görünmez ve `ortaokul` hücreleri farklılaşır. Her iki kaynak sürümünün hücreleri kaynak etiketiyle korundu; bu `ortaokul` kayıtları `TEYİT GEREKLİ` olarak işaretlendi.

## ÖDSGM 2019 Matematik Araştırması

`uluslararasi/odsgm2019_mat8.pdf`nin seçilebilir metni doğrudan kullanıldı. PDF 3-4 test düzeyi örneklem ve istatistiklerini; PDF 21-41, raporda ayrıntısı bulunan 21 çoktan seçmeli maddenin esas güçlük ve ayırt edicilik değerlerini verir. Her madde kaydının notunda öğrenme alanı ve bilişsel süreç taşındı. Kaynakta KR-20 katsayısı açık sayı olarak yer almadığından `kr20` kaydı üretilmedi. Kullanıcının bildirdiği devir notu yolu bu çalışma alanında bulunamadı; yöntem doğrudan PDF metnine dayandırıldı.

## Sütun sözlüğü (2026-09-08 eklendi — HAT B düzeltme turu)

Bu bölüm bağlayıcıdır: `odsgm-tablolar.csv`'ye yazan her parti bu tanımlara uyar.

- **`yil`** — daima **veri yılıdır**: satırdaki ölçümün ait olduğu sınav/veri yılı, raporun yayım yılı değil. Rapor yılı `rapor_dosyasi` etiketinin içindedir; ayrı sütun yoktur. Örnek: 2026 raporunun Tablo 9'unda `alt_kirilim=2018` olan satırın `yil`i `2018`dir. Veri yılı belirsiz satırda `yil` değiştirilmemiş, `not` alanına `TEYIT_GEREKLI: yil anlami belirsiz` yazılmıştır (2 satır, 2018 raporunun 2019 önerisi satırları).
- **`rapor_dosyasi`** — kaynak PDF'in sabit anonim etiketi; PDF'in dosya adı değildir. Bu turda sayfa içeriğinden doğrulanan iki karşılık: `2018_merkezi_sinav_raporu` → `17094056_2018_lgs_rapor.pdf` · `2019_merkezi_sinav_raporu` → `24094730_2019_Ortaogretim_Kurumlarina_Iliskin_Merkezi_Sinav.pdf` (klasör: `LGS\ODGSM rapor\`).
- **`pdf_sayfa`** — daima **fiziksel** sayfadır (PDF görüntüleyicideki sıra), basılı sayfa değildir ve **tek tam sayıdır** (`int()` ile okunur). 2018 ve 2019 merkezî sınav raporlarında fiziksel = basılı + 2'dir. İstisna: 2019 raporunun `pdf_sayfa=11` (2 metin kaydı) ve `pdf_sayfa=13` (Tablo 1, 8 kayıt) satırları baştan fiziksel yazılmıştır, kaydırılmaz. EK 2 satırlarında `36` değerini alır (yukarıda).
- **`kaynak_tipi`** — satırın kaynağın hangi öğesinden alındığı. Alabileceği değerler: `tablo` (2.871) · `ek` (3.240 — 2026-09-14: EK 3'ün 1.620 satırı eklendi, önceki değer 1.620) · `metin` (97) · `olcut_tanimi` (15 — ölçüm değil, kaynağın tanım/cetvel satırı; 2020-2022 raporlarının Tablo 6 ayırt edicilik band cetveli). Başka değer almaz.
- **`tablo_no`** — kaynaktaki tablo numarası (basılı haliyle). Satır tablodan gelmiyorsa boştur.
- **`olcut`** — ölçülen şeyin makine anahtarı (`sure`, `tam_puan_sayisi`, `okul_turu_ortalama`, `korelasyon`, …).
- **`alt_kirilim`** — ölçümün alt kırılım anahtarı: il, okul türü, yıl, alt test, `soru_N`, yüzdelik dilim vb.; ASCII küçük harf makine anahtarı. Ölçüm satırlarında veri yılını da taşır (bkz. `yil`).
- **`deger`** — kaynakta yazan değerin kendisi; nokta ondalıklı yazılır (`74.29`), baştaki sıfır düşmüş olabilir (`.40`). Kaynakta boş bırakılmış hücreye sıfır yakıştırılmaz; bu turda hiçbir `deger` hücresi değiştirilmemiştir.
- **`birim`** — `deger`in ölçeği, **kaynağın kendi ifadesiyle**. Farklı birimli satırlar birbiriyle karşılaştırılamaz. 2026-09-08 etiket düzeltmesiyle (`LEMMA-MERKEZ\uretim\BIRIM-ETIKET-EMRI.md`) `puan` etiketi artık yalnızca gerçek 100–500 merkezî sınav puanını taşır; alt test doğru sayısı, ham puan ve yazılı not kendi birimlerine ayrıldı. Birim tanımları:
  - **`puan`** (14 kayıt) — 100–500 merkezî sınav puanı (`okul_turu_ortalama` 5, `merkezi_sinav_puani_ortalamasi` 3, `merkezi_sinav_puani` 2) ve bu ölçeğin standart sapması (`merkezi_sinav_puani_standart_sapmasi` 3, `merkezi_sinav_puani_standart_sapma` 1). 2 OBP kaydı (`obp_ortalamasi`, 2026-09-08'e kadar `puan` idi) bu kutudan çıkarıldı: her iki değer de <100 olduğu için 100–500 ölçeğinde OLAMAZ, birim `TEYİT GEREKLİ` yapıldı (aşağıda ayrı madde).
  - **`TEYİT GEREKLİ`** (2 kayıt) — 2 OBP kaydı (`obp_ortalamasi`, 2025 raporu s.5 t.4, yüzdelik dilim 1 ve 5; değerler 98,97 ve 98,14). Kaynak OBP'yi 100–500 ölçeğine ölçeklendiğini söylüyor ama bu iki değer o aralıkta değil; gerçek ölçek doğrulanamadı, 2026-09-08'de `puan`dan çıkarıldı.
  - **`dogru_sayisi`** (93 kayıt) — alt test doğru cevap sayısı ortalaması (`dogru_cevap_ortalamasi` 49, `medyan` 1) ve onun standart sapması (`standart_sapma` 43 — miras kuralıyla).
  - **`ham_puan`** (48 kayıt) — alt test ham puan / net sayısı ortalaması (`net_ortalamasi` 6) ve onun standart sapması (`standart_sapma` 6 — miras kuralıyla; kaynak başlığı: "Ham Puan (Net Sayısı) Ortalamaları"), ayrıca 2018 raporunun `okul_turu_ortalama` ölçütü (36 kayıt, 20 soruluk alt test net sayısı — aynı `olcut` adı 2018'in başka bir tablosunda (s.32 t.7) 100–500 merkezî sınav puanını taşıdığında `puan` birimine girer, karıştırılmamalıdır).
  - **`yazili_not`** (42 kayıt) — okul yazılı not ortalaması (`yazili_not_ortalamasi`), 0–100 ölçeği; sınav puanı değil.
  - Diğer birimler: `kisi`, `yuzde`, `oran_0_1`, `katsayi`, `soru`, `il`, `dakika`, `bina`, `okul`, `merkez`, `salon`.
  - `dogru_sayisi`, `kisi`, `yuzde` aynı şey değildir.
  - Dosyada ölçülen envanter (2026-09-14, EK 3 eklendikten sonra): `kisi` 4.470 (2.850 + EK 3'ün 1.620'si) · `yuzde` 1.089 · `oran_0_1` 275 · `dogru_sayisi` 93 · `katsayi` 55 · `soru` 45 · `ham_puan` 48 · `yazili_not` 42 · `il` 32 · `dakika` 22 · `bina` 20 · `okul` 10 · `puan` 14 · `TEYİT GEREKLİ` 2 · `merkez` 3 · `salon` 3.
- **`populasyon`** — satırın ait olduğu analiz grubu: `sinava_giren` · `yerlesen`. Kaynakta tekil grup ayrışmadığında `TEYİT GEREKLİ` etiketiyle bırakılmıştır (bkz. Popülasyon bölümü). 2018 raporunun güncel dağılımı (2026-09-14 ölçüldü): `yerlesen` 167 · `sinava_giren` 26 · `TEYİT GEREKLİ` 36.
- **`not`** — sınır durumu notu: kaynak içi çelişkiler, `TEYİT GEREKLİ` işaretleri, band tanımı (`olcut_tanimi` satırları), EK 2 sayfa aralığı, soru sayısı vb. Boş olabilir.
- **`gorunen_ad`** — `alt_kirilim` makine anahtarının kaynakta geçen resmî Türkçe görünen adı (ör. `sanliurfa` → `Şanlıurfa`); çoğu satırda boştur.

### `soru_N` anahtarları (ÖDSGM 2019 Matematik Araştırması satırları) — kimlik tuzağı

`alt_kirilim`'deki `soru_1 … soru_21` anahtarları **basılı soru numarası DEĞİLDİR**; Lemma'nın kendi sıra sayacıdır. **Basılı numara = `soru_N` + 9** (`soru_1` = basılı 10, `soru_9` = basılı 18, `soru_13` = basılı 22, `soru_17` = basılı 26). Kaynakta üçüncü bir numaralandırma daha vardır (`Scale-Item` = basılı − 5) ve `soru_N` ile **çarpışır**: `1-13` Scale-Item'ı `soru_13`'ün sayfası değildir. Ayrıca bu tablo sınavın **25** çoktan seçmeli maddesinden yalnız **21**'ini kapsar; s.10/13/14/17'deki dört madde bu CSV'de **yoktur.**

## Değişiklik kaydı

- **2026-09-14 — İ1 emri: EK 3 eklendi, popülasyon zemini doğrulandı.** İş emri "2018 raporunun EK 3/Tablo 9.B'si eksik" diyordu; bu **yanlış rapor yılıydı** — EK 3 ve Tablo 9.B 2018'de değil **2019** raporunda var (2018'de yalnız EK 1 var, TOC doğrulandı). 2019'un EK 3'ü (1.620 satır, yöntem yukarıda) eklendi; Tablo 9.B ayrıca eklenmedi çünkü İstanbul için EK 3'ün bir alt kümesi (kanıt yukarıda). Popülasyon tarafında (HATA 1) zemin kontrolünde CSV'nin **zaten düzeltilmiş** olduğu görüldü: 30 satır 11 Eylül'de `sinava_giren`→`yerlesen` yapılmış (`1e6eb49`), 12 `bos_birakma` satırı 12 Eylül'de ayrıca `yerlesen`→`TEYİT GEREKLİ` çekilmiş (çalışma kopyasında commit'lenmemiş duruyordu — bu turda dokunulmadı, olduğu gibi bırakıldı). Kalan 26 `sinava_giren` satırı tek tek kontrol edildi, hatalı bulunmadı. Yedek: `odsgm-tablolar.csv.bak-i1-20260914`.
- **2026-09-08 — `birim` etiket düzeltmesi** (`LEMMA-MERKEZ\uretim\BIRIM-ETIKET-EMRI.md`). Kural: `birim=puan` etiketi dört ayrı ölçeği aynı kutuya koyuyordu; her kayıt `olcut` değerine göre doğru birime taşındı. 147 hücre değişti. `standart_sapma` kayıtları aynı `rapor_dosyasi` + `tablo_no` + `alt_kirilim` üçlüsündeki kardeş ortalama satırının birimini miras aldı. Sonuç: `puan` 163→16 · `dogru_sayisi` 0→93 · `ham_puan` 36→48 · `yazili_not` 0→42. Satır/sütun sayısı ve `birim` dışı tüm hücreler korunmuştur.
