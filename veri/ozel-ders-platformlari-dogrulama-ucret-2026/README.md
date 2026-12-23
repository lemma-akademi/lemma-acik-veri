# Türkiye Online LGS Matematik Özel Ders Platformları Öğretmen Doğrulama Ücret Karşılaştırma 2026

Lemma Akademi'nin güven beyanı sayımında (4 Aralık 2026) 7 platform için 42 kontrol sorusunun 24'üne açık cevap vardı. Kalan 18'inde okunan sayfada bilgi yoktu. Veli bu veriden, hangi kontrolü platformun üstlendiğini, hangisini kendisinin yapacağını görebilir, 10 platformun arama ile ödeme yolunu yan yana koyabilir ve 6 platformun yayımladığı ders ücretini hangi ölçüyle verdiğine bakabilir.

## Ne içerir

CSV dosyası 58 satırdır: 7 platform × 6 kontrol sorusu (42 satır), 10 platformun arama ve ödeme kaydı (10 satır) ve 6 platformun ücret kaydı (6 satır).

| Sütun | Anlamı |
|---|---|
| tablo | `guven`, `arama_odeme` ya da `ucret` |
| platform | Platformun adı |
| kontrol_sorusu | kimlik, belge, adli_sicil, odeme, yorum, deneme |
| kod | platform_kontrolu, platform_beyani, taraflara_birakilmis, platform_sunuyor, sayfada_yazmiyor |
| hesap_acik_cevap | Kod `sayfada_yazmiyor` dışındaysa 1, değilse 0 |
| arama_yolu | Velinin öğretmene ulaşma yolu |
| odeme_bilgisi | Sayfada yazan ücret ya da ödeme bilgisi |
| ucret_alt_tl | Yayımlanan aralığın alt ucu, TL |
| ucret_orta_tl | Ortadaki değer, TL; yayımlanmadıysa boş |
| ucret_ust_tl | Yayımlanan aralığın üst ucu, TL |
| ders_suresi_dk | Ücretin ait olduğu dakika; yazmıyorsa boş |
| ucret_olcusu | ortanca, orta değer, talebe bağlı aralık ya da üyelik tarifesi |
| kaynak_sayfa | Verinin derlendiği Lemma sayfası |
| tarih | Okuma tarihi |

Güven satırları 4 Aralık 2026 okumasıdır. Arama satırları 22–23 Eylül 2026 taramasındandır; Özel Ders Alanı, Tutoryum, Dersveral ve HemenHoca'nın ödeme bilgisi 4 Aralık'ta, Armut'unki sözleşmesinin 14 Aralık okumasıyla güncellendi.

Ücret satırlarında ölçüler farklı türdedir, tek sıralamaya girmez. Aralıkların anlamı da platforma göre değişir:

| Platform | Kapsam | Alt ve üst uç neyi gösteriyor |
|---|---|---|
| Tutoryum | LGS matematik; online ve yüz yüze, tamamı birebir değil | İlanların ortadaki yarısı |
| Öğretmenly | Online LGS hazırlık | İlan aralığı |
| Özel Ek Ders | Genel matematik | İlanların ortadaki yarısı |
| KursBul | Genel matematik | Çoğunluk aralığı |
| Armut | Online LGS matematik | Talep detayına bağlı aralık |
| GoStudent | Genel okul ve dil dersleri | 12 aylık üyelik örnekleri |

Öğretmenly adı bazı sayfalarda Ogretmenly diye de yazılır; dosyada tek biçim kullanıldı. Ücret satırlarının tarihi okuma günüdür; platformun fiyatı o gün güncellediğini göstermez.

## Nasıl okunur

`kod` sütunu platformun beyanını sınıflar, beyanın doğru uygulandığını göstermez. "Taraflara bırakılmış" kaydı, velinin kontrolü yaptığı anlamına gelmez.

Örnek hesap, soru başına açık cevabı saymaktır. `hesap_acik_cevap` sütununu soruya göre toplayın.

1. Ödeme: 7 platformun 7'si.
2. Belge: 5.
3. Deneme: 5.
4. Yorum: 4.
5. Adli sicil: 2.
6. Kimlik: 1.
7. Toplam: 7 + 5 + 5 + 4 + 2 + 1 = 24 açık cevap; 42 − 24 = 18 boş kayıt.

Kimlik için 7 platformun yalnız 1'inde, adli sicil için 2'sinde açık cevap var; bu iki kontrolü öğretmenden siz isteyin.

Lemma satırı 42 kayıtlık sayıma katılmadı. Kendi koşulu şöyledir: öğretmenin adı ve deneyimi dersten önce paylaşılır, istenirse adli sicil kaydı gönderilir. Ders başı ücret haftada 1–2 derste 1.350 TL, 3–4 derste 1.250 TL, 5 ve üzeri derste 1.100 TL'dir ve ödeme o haftanın derslerinden sonra yapılır. Bir Lemma dersi 50 dakikadır; `ders_suresi_dk` sütununda 60 yazan bir tutarla aynı süreyi anlatmaz. Kayıt arşivi, denemeler, yanlış analizi ve raporlar bu ücretin içindedir. Dersleri kurucu öğretmenimiz Muhammed Erin verir; ekibimizdeki öğretmenleri de belirlediğimiz kriterlere göre öğrenciyle biz eşleştiriyoruz.

## Lisans

CC BY 4.0. Kullanırken Lemma Akademi'ye ve okuma tarihine atıf verin.

## Kaynak ve yöntem

Her platform için aynı altı soruya platformun yardım, sözleşme, koşul, fiyat ve koruma sayfalarında cevap arandı. Bir ölçütün en az bir bölümüne cevap varsa o ölçüt bir kez sayıldı. Kontrollerin fiilen yapılıp yapılmadığı sınanmadı. Bir bilginin yazmaması platformun onu yapmadığını göstermez.

Açıklamalar ve kaynak adresleri: [LGS matematik öğretmeni bulma platformları](https://lemmaakademi.com/lgs-matematik-ogretmeni-bulma-platformlari)

Veri kaydı: Öğretmen bulma platformlarında güven beyanları 2026, Zenodo, [https://doi.org/10.5281/zenodo.24887871](https://doi.org/10.5281/zenodo.24887871)
