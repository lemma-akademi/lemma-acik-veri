# Türkiye Matematik Özel Ders Öğretmeni Kurs Fiyatları 2026 Aylık Paket Ders Ücreti LGS

Lemma Ücret Sayımı'nın (14 Aralık 2026, 262 ilan) 1.333 TL'lik orta ilan ücretiyle haftada iki ders dört haftada 10.664 TL eder. Aynı sayıda 50 dakikalık derste Lemma program bedeli 10.800 TL'dir. İlk tutar yalnız ders saatidir, ikincisi takip işlerini de kapsar; sıralamak için kullanılmamalıdır.

Veri seti, bir velinin aylık toplamını üç ayrı kalem türünde kurmasına yarar: birebir ya da iki kişilik program, ilan üzerinden ders saati ve yıllık online kurs paketi.

## Ne içerir

`33-k6-GitHub-veri.csv` dosyasında 23 veri satırı vardır. Beş satır birebir programı, beş satır iki kişilik programı, beş satır orta ilan ücretiyle aynı ders sayısını, sekiz satır online LGS paketlerini gösterir.

| Sütun | Anlamı |
|---|---|
| `tur` | Kalemin türü: birebir_program, iki_kisilik_program, ilan_ders_saati, online_paket |
| `ad` | Satırın adı ya da paket adı |
| `haftalik_ders` | Haftada alınan ders sayısı |
| `ders_basi_tl` | Ders başı tutar; iki kişilikte kişi başı |
| `hesap_dort_haftalik_tl` | Ders başı × haftalık ders × 4 |
| `paket_fiyati_tl` | Satış sayfasındaki paket fiyatı |
| `kdv_notu` | Fiyata KDV eklenip eklenmediği |
| `kapsam` | Tutarın neyi satın aldığı |
| `satis_notu` | Satış sayfasının satışa dair notu |
| `kaynak_sayfa` | Değerin alındığı lemmaakademi.com sayfası |
| `tarih` | Fiyatın ya da sayımın tarihi |

Paket satırlarında dört haftalık hesap boştur. Paketlerin kapsamı ve süresi farklıdır, çoğu birden çok dersi içerir; aya bölmek yanıltır.

## Nasıl okunur

Önce ders sayınızı seçin, sonra satırın `kapsam` sütununu okuyun. Haftada üç ders için örnek hesap şöyledir.

1. Birebir program: 3 × 1.250 × 4 = 15.000 TL.
2. İki kişilik program, kişi başı: 3 × 1.100 × 4 = 13.200 TL.
3. Orta ilan ücreti, yalnız ders saati: 3 × 1.333 × 4 = 15.996 TL.

Lemma'nın birebir kademesi haftalık sayıya bağlıdır: bir ve iki derste 1.350 TL, üç ve dörtte 1.250 TL, beşten itibaren 1.100 TL. Üçüncü satıra deneme, yanlış analizi, rapor ya da materyal ayrıca ücretliyse eklenir. Program satırlarında kayıt ücreti yoktur ve ödeme her haftanın derslerinden sonra yapılır. Tablodaki toplamlar dört haftanın da aynı düzende geçtiğini varsayar. Ders alınmayan haftada ödeme çıkmaz. Dört hafta bir takvim ayına eşit değildir.

En düşük tutarlı 18.900 TL'lik satır dahil iki tonguç paketinde okuma günü satış açık görünmüyordu; sayfada "Gelince Haber Ver" yazıyordu. O paketlerin 216 saati bütün derslerin toplamıdır. Paket satırları için aylık taksit varsa onu ayrıca sorun. Doping Hafıza'nın tüm dersler paketinde satış sayfası 12 taksitte aylık 3.575 TL gösteriyordu.

İlan satırı tek siteden, Tutoryum'dan gelen beyandır; gerçekleşen ödeme değildir.

Dersleri kurucu öğretmenimiz Muhammed Erin verir; ekibimizdeki öğretmenleri de belirlediğimiz kriterlere göre öğrenciyle biz eşleştiriyoruz.

## Lisans

CC BY 4.0. Kaynak göstererek kopyalayabilir, işleyebilir ve yeniden yayımlayabilirsiniz.

## Kaynak ve yöntem

İlan ortancası Lemma Ücret Sayımı'ndan gelir: 14 Aralık 2026'da Tutoryum'da okunan 262 birebir LGS matematik ilanı, 60 dakikaya çevrilmiş. Program kademeleri 11 Aralık 2026 tarihli Lemma ücret listesidir. Paket fiyatları sağlayıcıların satış sayfalarından 11 Aralık 2026'da okundu. `hesap_` sütunu çarpımdır.

[Ders sayısına göre ücretler](https://lemmaakademi.com/lgs-matematik-ozel-ders-ucretleri)

Veri kaydı: Lemma Ücret Sayımı, Zenodo, [https://doi.org/10.5281/zenodo.25304928](https://doi.org/10.5281/zenodo.25304928)
