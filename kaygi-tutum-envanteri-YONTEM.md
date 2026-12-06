# Ortaokul öğrencilerinde matematik kaygısı, sınav kaygısı, tutum ve öz yeterlik: bulgu envanteri — yöntem

Sürüm 1 · 1 Aralık 2026 · Lemma Akademi · CC BY 4.0

## Ne var
- `kaygi-tutum-envanteri.csv`: 18 kaynaktan 115 bulgu satırı. Bir satır = bir kaynağın bir bulgusu. Aynı bulgu birden çok
  kaynakta çıktıysa satırlar birleştirilmez; kaç bağımsız çalışmada göründüğü buradan sayılır.
- `kaygi-tutum-kaynaklar.csv`: 18 kaynağın tam künyesi (başlık, yayın yeri, cilt/sayı, sayfa, DOI ya da YÖK tez numarası),
  satır sayısı ve künyenin nereden kontrol edildiği. `kaynak_id` iki dosyayı bağlar.

Dosyalar UTF-8, virgül ayraçlı, tüm alanlar çift tırnaklı.

## Kapsam
5–8. sınıf **öğrenci** örneklemli, matematiğe ya da sınava yönelik duyuşsal değişken ölçen çalışmalar: matematik kaygısı,
sınav kaygısı, tutum, öz yeterlik, motivasyon, öz düzenleme. Kapsam kararı çalışmanın kendi örneklemine göre verildi:
- `KAPSAM_İÇİ` 80 satır · `KISMİ` 34 satır (örneklem kapsam içi, bulguların bir kısmı başka alana ait; yalnız kapsam içi
  bulgular satır oldu) · `KAPSAM_DIŞI` 1 satır (meslek lisesi örneklemli tek durum çalışması; künye listede bırakıldı,
  bulgu açılmadı).

## Kaynaklar
21 tam metin dosyası açıldı; 3'ü bulgular bölümü olmayan veri tabanı önizlemesi olduğu için elendi; 18'i kodlandı
(16 makale, 2 yüksek lisans tezi; yayın yılları 2005–2024). Bu sürüm sistematik bir derleme değildir: kaynaklar beş konu
başlığında toplanmış tam metinlerdir ve arama kaydı bu pakette yoktur. Bulgular Türkiye geneline genellenemez.

## Sütunlar (24 + `satir_no`)
| Sütun | Anlamı |
|---|---|
| `kaynak_id` | `MAKALE:<DOI>`; DOI yoksa `<dergi>-<cilt>(<sayı>)-<yıl>-<sayfa>`; tezde YÖK tez numarası |
| `yazar`, `yil`, `dergi`, `tur` | Künye; `tur`: MAKALE / YL |
| `kapsam`, `orneklem_grubu`, `sinif` | Kapsam kararı ve dayanağı; `sinif` karma ise kırılım `not`'ta |
| `n` | O bulgunun analizine giren katılımcı sayısı; kaynakta açıkça yazmıyorsa boş (8 satır) |
| `il` | Uygulama ili; kaynak yazmıyorsa boş (31 satır), yazarın kurumundan çıkarılmadı |
| `veri_yili` | Verinin toplandığı eğitim-öğretim yılı; yazmıyorsa `TEYİT GEREKLİ` |
| `yapi` | Ölçülen yapı; ölçeğe göre seçildi, alt boyut adına göre değil |
| `olcek_adi`, `olcek_guvenirlik` | Ölçeğin kaynaktaki adı ve künyesi; çalışmanın kendi hesapladığı Cronbach α |
| `yontem` | Araştırma deseni |
| `bulgu_tipi` | DÜZEY (tek grup ortalaması) · FARK · İLİŞKİ (korelasyon) · YORDAMA (regresyon) · NİTEL · PSİKOMETRİ |
| `bulgu` | Bulgunun kendi cümlemizle özeti; nedensel fiil yok (korelasyon nedensellik değildir) |
| `degisken` | Fark ya da ilişkinin hangi değişkene göre olduğu; DÜZEY satırında boş |
| `deger` | Kaynaktaki sayı, test adıyla birebir |
| `etki_yonu` | POZİTİF · NEGATİF · FARK YOK · YÖN BELİRSİZ; DÜZEY satırında boş |
| `anlamli` | EVET (kaynak p<.05 diyor) · HAYIR · BELİRTİLMEMİŞ |
| `guven` | 3: künyeli ölçek + çalışmanın kendi α ≥ .70 + n ≥ 100 + test istatistiği ve p · 2: biri eksik · 1: ikisi ya da daha fazlası eksik, nitel ya da n < 30 |
| `sayfa_ref` | Bulgunun kaynaktaki yeri (tablo, sayfa); 115 satırın hepsinde dolu |
| `not` | Sınır durumlar, kaynağın iç çelişkileri, `TEYİT GEREKLİ` gerekçeleri |

## Kodlama kuralları (`not` sütununda KT kodlarıyla anılır)
KT1 rakam uydurulmaz; kaynağın hesaplamadığı istatistik hesaplanmaz · KT2 emin olunmayan yere `TEYİT GEREKLİ` · KT3 kaynaktan
uzun alıntı yok · KT4 bir kaynak bir satır değildir · KT5 kapsam dışı silinmez, işaretlenir · KT6 ölçek adı uydurulmaz ·
KT7 "anlamlı fark yok" da bir bulgudur, satır açılır (32 satır `FARK YOK`) · KT8 nedensel fiil yok · KT9 tanı dili yok ·
KT10 özet ile tablo arasındaki n çelişkisi `not`'ta gösterilir, analize giren n yazılır · KT11 kaynağın iç çelişkisi
düzeltilmez, kaydedilir (ör. metin p>0,05 derken tablo p=0,000 veriyorsa tablodaki değer yazılır).

## Dağılım
- Bulgu tipi: FARK 61 · İLİŞKİ 20 · DÜZEY 16 · YORDAMA 15 · NİTEL 1 · PSİKOMETRİ 1 · (kapsam dışı künye) 1
- Yapı: matematik kaygısı 35 · tutum 28 · öz yeterlik 19 · sınav kaygısı 13 · öz düzenleme 9 · motivasyon 7 · çift yapılı 3 · LGS algısı 1
- Güven: 3 → 66 · 2 → 35 · 1 → 13 · Sınıf: karma 81 · 8. sınıf 33
- İl yazılı satırlar: İstanbul 38 · Elazığ 13 · Ankara 9 · Aksaray 7 · Burdur 6 · Kocaeli 5 · Bitlis 4 · Gaziantep 2
- 59 satırda en az bir `TEYİT GEREKLİ` işareti var.

## Nasıl üretildi ve neyi doğrulamadık
- Kodlama Eylül 2026'da yapay zekâ yardımıyla (Claude), yukarıdaki protokolle, üç partide yapıldı; ardından ayrı bir denetim
  turu sayımları diskten yeniden kurdu, parti kesişimlerinin boş olduğunu (hiçbir kaynağın iki kez kodlanmadığını) doğruladı ve
  bir kaynağın satırını PDF'le karşılaştırdı.
- 1 Aralık 2026'da iki satır daha kaynağın PDF'iyle karşılaştırıldı (Mert ve Baş, 2019; Tablo 6 s. 741 ve Şekil 3 s. 743):
  n, ortalama, standart sapma, α, regresyon katsayısı ve açıklanan varyans birebir tuttu; makalede uygulama ili ve regresyona
  giren n yazmadığı için boş bırakılmaları doğru.
- **İnsan ikinci kodlayıcı yok;** kodlayıcılar arası uyum hesaplanmadı. 18 kaynağın 2'sinde (Balgamış ve Akgül, 2024; Mert ve Baş, 2019) satırlar PDF'e karşı denetlendi,
  kalanlarda sayılar kodlamanın iç tutarlılığına dayanır. Kullanmadan önce ilgili satırın `sayfa_ref` alanından kaynağa bakın.
- `veri_yili` alanları kaynaklarla çapraz kontrol edilmedi.
- Künyeler `kaygi-tutum-kaynaklar.csv`'de, her kaynağın PDF ilk sayfasıyla karşılaştırıldı; ilk sayfada görünmeyen alanlar
  (bazı DOI'ler ve bitiş sayfaları) `kunye_kontrolu` sütununda belirtildi.

## Yayın sürümünde yapılan değişiklikler (kodlama dosyalarına göre)
- Üç parti tek dosyada birleştirildi; `satir_no` eklendi.
- Lemma'nın iç sayfa eşleme sütunları (`v_eslemesi`, `sayfa_eslemesi`) çıkarıldı; `not` sütununda 30 satırdan iç sayfa
  yönlendirme cümleleri silindi. Hiçbir bulgu, sayı ya da gerekçe cümlesi değiştirilmedi.

## Kullanım
Bu veriyi kullanan Lemma sayfası: https://lemmaakademi.com/sinav-kaygisi-ve-matematik-kaygisi (sayfa envanterin 7 kaynağını
kullanır; sayfadaki iki uluslararası meta-analiz ve LGS karşılaştırma kaynakları bu envanterin dışındadır).
Atıf: Lemma Akademi (2026). *Ortaokul öğrencilerinde matematik kaygısı, sınav kaygısı, tutum ve öz yeterlik: 18 çalışmadan
115 bulgu.* Zenodo. DOI: (yayımlanınca)
