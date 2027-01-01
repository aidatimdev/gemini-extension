# Ay sonu ve yönetim kurulu raporu

Bir tesisin ay sonu özetini, yönetim kurulu toplantısı raporunu hazırlarken ya da ayın aidatını borçlandırırken.

Rapor işleri yalnız okur; kayıt oluşturmaz. Aylık borçlandırma kayıt oluşturur ve iki adımlıdır.

## Ay sonu özeti

1. Tesis ve ay belli değilse sor. "Geçen ay" gibi ifadeleri tarihe çevirip kullanıcıya teyit ettir.
2. Gelir, gider ve kapanış bakiyesi: `kasa_bilancosu`.
3. Açık alacak: `alacak_listesi`.
4. Dönemde vadesi gelen ödenmemiş masraflar için `masraf_listesi` aracının ödenmemiş görünümünü kullan. Cari bazında güncel bakiye gerekiyorsa `odenecek_faturalar` çağır.
5. İstenirse kasa ve banka bakiyeleri: `kasa_bakiyeleri`.
6. Özeti yaz:
   - Dönem ve verinin ait olduğu an.
   - Gelir, gider, kapanış bakiyesi.
   - En büyük gider kategorileri.
   - Açık alacak toplamı ve ödenmemiş fatura toplamı.
   - Dikkat edilmesi gerekenler (ör. vadesi geçmiş büyük fatura).

Tutarları araç çıktısından aynen al. İki aracın toplamını birbirinden çıkararak yeni bir tutar üretme; gerekiyorsa iki tutarı ayrı ayrı göster.

## Yönetim kurulu raporu

1. Tesis ve dönem (çoğu zaman üç ay ya da bir yıl) belli değilse sor.
2. `kasa_bilancosu` ile dönemin gelir, gider ve bakiyesini al. Ay ay görünüm isteniyorsa `aylik_bilanco`.
3. `alacak_listesi` ile açık alacağın özetini al.
4. `masraf_listesi` ile dönemin en büyük masraflarını (tutara göre sıralı) ve kategori dağılımını al.
5. Raporu başlıklarla yaz: dönem özeti, gelirler, giderler (kategori bazında), alacak durumu, ödenmemiş yükümlülükler, öneriler.

Kurallar:

- Yönetim kurulu raporuna **sakin adı yazma**; yalnız toplamları ve kategorileri ver. Borçlu adları ayrı ve yetkili kişilere gösterilecek bir listedir.
- Araç bir bilgiyi döndürmüyorsa (ör. bütçe karşılaştırması) raporda o başlığı açma ya da bilginin olmadığını yaz.
- Rapor uzun olacaksa önce başlıkları öner, kullanıcı onaylayınca doldur.

## Aylık borçlandırma

1. `baglanti_bilgisi` çıktısında `islem.toplu` kapalıysa ya da `borclandirma_hazirla` listende yoksa bu işin Aidatım panelinden yapılacağını söyle.
2. `tahakkuk_listesi` ile aynı tesis, kategori ve tahakkuk tarihlerini `odeme_durumu: tumu` seçerek denetle. Ödenmiş eşleşmeleri de kullanıcıya göster.
3. Kullanıcıya sor: kategori (`kategori_listesi`), tutar ve tutarın anlamı (mesken başına, eşit dağıtım, metrekareye göre), borç tarihi, son ödeme tarihi, açıklama. Gecikme zammı oranı verilmezse kategorinin ya da panelin varsayılanı kullanılır; önizleme hangisi olduğunu söyler.
4. `borclandirma_hazirla` ile önizleme hazırla.
5. Mesken sayısını, toplamı, oranı, borçlanmayan meskenleri ve uyarıları göster. "Olası tekrar" uyarısını atlama.
6. Açık onaydan sonra onay aracını çağır. Sonucu aynı dönem ve kategoriyle `tahakkuk_listesi` üzerinden doğrula.

Borçlandırma SMS göndermez. Sakinin avansı varsa Aidatım yeni borca kendi kuralıyla mahsup eder.

## Tekrarlı borçlandırma

1. Her taksit dönemini ödenmiş tahakkuklar dahil denetle. Başlangıç ve vade, taksit sayısı, kategori ve mesken başına sabit tutarı netleştir.
2. `tekrarli_borclandirma_hazirla` ile dönemleri, mesken sayısını ve genel toplamı önizle.
3. Açık onaydan sonra yazılan dönemleri `tahakkuk_listesi` ile doğrula.

Sayaç için [sayac-borclandirmasi.md](sayac-borclandirmasi.md), kapanış hareketleri için [gun-sonu-ve-kasa-denetimi.md](gun-sonu-ve-kasa-denetimi.md) akışını izle.
