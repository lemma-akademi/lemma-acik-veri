# Türkiye 2026 LGS Matematik Özel Ders Saatlik Ücret 40 Dakika Fiyatları

Lemma Ücret Sayımı'nın 60 dakikalık 1.333 TL ortancası (14 Aralık 2026, 262 ilan) bu veri dosyasında 889 TL'lik 40 dakika karşılığıyla birlikte durur. Dosya, sayımın beş noktasını 40, 50 ve 90 dakikaya orantılayarak verir. Hesap sütunlarının adı `hesap_` ile başlar; bunlar ilanlarda yazan fiyatlar değildir.

## Ne içerir

`40-k8-GitHub-veri.csv` dosyasında 5 veri satırı vardır: ortadaki yarının alt sınırı, ortanca, üst sınırı ve iki ders yeri grubunun ortancası.

| Sütun | Anlamı |
|---|---|
| `olcu` | Satırdaki noktanın adı |
| `ilan_sayisi` | Değerin dayandığı ilan adedi |
| `ucret_60dk_tl` | Sayımdaki 60 dakikalık tutar |
| `hesap_40dk_tl` | 60 dakikalık tutar × 40 ÷ 60 |
| `hesap_50dk_tl` | 60 dakikalık tutar × 50 ÷ 60 |
| `hesap_90dk_tl` | 60 dakikalık tutar × 90 ÷ 60 |
| `kaynak_sayfa` | Sayının yayımlandığı sayfa |
| `tarih` | Sayımın okunduğu gün |

Dosyanın dayandığı 262 ilan, 463 matematik ilanının 8. sınıfa ya da LGS'ye yönelik birebir olanlarıdır; kaynak site Tutoryum'dur. Bir ilan birden fazla ders yeri gösterdiğinde sayıma en ucuz seçeneği girdi. Tutarlar öğretmenlerin ilanda istediği ücretlerdir.

## Nasıl okunur

Elinizde 40 dakikalık bir teklif olsun ve ortadaki yarıyla karşılaştırmak isteyin:

1. `hesap_40dk_tl` sütunundan alt sınırı okuyun: 667 TL.
2. Aynı sütundan üst sınırı okuyun: 1.313 TL.
3. Teklifiniz bu iki sayının arasındaysa ilanların ortadaki yarısının çevrilmiş bandındadır.
4. Ortancadan uzaklığı bulmak için teklifinizden 889 TL'yi çıkarın.

Bir örnek: yüz yüze grubunun 40 dakikalık karşılığı 1.500 × 40 ÷ 60 = 1.000 TL'dir; bu satır ortancanın 111 TL üstünde, üst sınırın 313 TL altındadır. Aynı tabloyu 50 dakikalık bir teklif için `hesap_50dk_tl` sütunundan okuyun. Lemma'nın ders başı kademeleri (1.350, 1.250, 1.100 TL; sırasıyla haftada 1–2, 3–4 ve 5 ve üzeri ders) bu dosyaya konmadı, çünkü onlar 50 dakikalık derslerle yürüyen haftalık program bedelidir ve ilan ders saatiyle aynı şeyi ölçmez.

Dersleri kurucu öğretmenimiz Muhammed Erin verir; ekibimizdeki öğretmenleri de belirlediğimiz kriterlere göre öğrenciyle biz eşleştiriyoruz.

## Lisans

Bu veri dosyası CC BY 4.0 ile paylaşılır. Kullanırken Lemma Akademi'yi, sayımın adını ve 14 Aralık 2026 tarihini belirtin. Hesap sütunlarını alıntılıyorsanız hesap olduklarını da yazın.

## Kaynak ve yöntem

Kaynak Lemma'nın 262 ilanlık Tutoryum sayımıdır. Ortanca, fiyatlar sıralandığında ortaya düşen değerdir; aritmetik ortalama verilmez. Çevrilen değerler tam liraya yuvarlandı. Süresi yazmayan bir teklifi bu dosyayla karşılaştırmayın. Süre başına ücretin platformlarda nasıl yayımlandığı [Lemma'nın karşılaştırma sayfasında](https://lemmaakademi.com/lgs-ozel-ders-dakika-ucret-karsilastirma) anlatılır.

Veri kaydı: Lemma Ücret Sayımı, Zenodo, [https://doi.org/10.5281/zenodo.25304928](https://doi.org/10.5281/zenodo.25304928)
