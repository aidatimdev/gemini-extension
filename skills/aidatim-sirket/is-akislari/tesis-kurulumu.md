# Tesis kurulumu, blok, mesken ve başvuru

Etkin bir tesise blok veya mesken eklerken ya da bekleyen sakin başvurusunu karara bağlarken.

## Blok ve mesken

1. `tesis_listesi` ve `tesis_bilgileri` ile site, bina ve mevcut blokları doğrula. Yeni ana tesis açılışı panelden yapılır. Mesken ve sakin sayısı istenirse `tesis_ozeti` kullan ve site-blok sayımını `mesken_listesi` ile çapraz doğrula ([okuma örnekleri](okuma-ornekleri.md)). `tesis_ozeti` sakin kaydı sayısıdır, kişi sayısı değildir.
2. Blok eklemek veya adını değiştirmek için `blok_hazirla` çağır. Güncellemede mevcut blok refini ver. Önizlemeyi açık onaydan sonra uygula ve `tesis_bilgileri` ile denetle.
3. `mesken_listesi` ile numarayı kontrol et. `gorunum: turler` ile mesken türü refini al. Yeni kart için tesis, numara, kat, alan ve türü doğrula. Düzenlemede `mesken_karti` ile mevcut kartı bul ve yalnız değişecek alanları hazırla.
4. `mesken_hazirla` önizlemesinde önceki ve yeni değerleri göster. Açık onaydan sonra `mesken_karti` ile kaydı doğrula.
5. Sakin ataması istenirse [malik-degisikligi-ve-sakin-hareketleri.md](malik-degisikligi-ve-sakin-hareketleri.md) akışını izle.

## Sakin başvurusu

1. `basvuru_listesi` ile yetkili tesiste bekleyen kayıt ve başvuru refini bul. Başvurunun verilerini ve ilgili kartı incele.
2. Kullanıcı kararını belirleyince `basvuru_karari_hazirla` ile uygulanacak alanları veya ret nedenini göster. Ret nedeni Online İşlemler'de görünür. Silme türündeki başvuru için yalnız ret hazırlanabilir.
3. Açık onaydan sonra işlem sonucunu ve bekleyen başvuru listesini denetle. Listeden kalkmayı tek başına karar kanıtı sayma.

Tesis bilgi kartında sözleşme, anlaşma, yetkili kişi ve muafiyet için `tesis_sozlesmeleri`, personel bilgisi için `tesis_personeli`, kayıtlı abonelikler için `tesis_abonelikleri` kullan.

## Abonelik, sözleşme ve muafiyet

Tesis bilgi kartındaki bu kayıtları eklerken veya değiştirirken. Araçlar `tesis_abonelik_ekle_hazirla`, `tesis_abonelik_guncelle_hazirla`, `tesis_sozlesme_ekle_hazirla`, `tesis_sozlesme_guncelle_hazirla`, `tesis_muafiyet_ekle_hazirla` ve `tesis_muafiyet_guncelle_hazirla` olarak adlanır.

1. **Keşif.** Önce `tesis_listesi` ile tesisi, sonra `tesis_abonelikleri` ve `tesis_sozlesmeleri` ile mevcut kayıtları oku. Sözleşme ve muafiyet için `tesis_sozlesmeleri` içindeki ilgili bölümü kullan. Aynı kaydın zaten var olup olmadığına buradan bak. Varsa yeni kayıt açma, güncelle.
2. **Uygun gerçek kayıt.** Kategori ve cari için ilgili okuma araçlarından dönen gerçek kayıtları kullan, tahmin etme. Periyodik sözleşmede gerekirse kasayı da okumadan seç. Güncellemede `tesis` kaydın gerçekten ait olduğu tesis, `kayit` okumadan dönen `abonelik:…`, `sozlesme:…` veya `muafiyet:…` refidir. Aynı tesis ailesi içinde taşımak için `yeni_tesis` ver, başka aileye taşınamaz. Muafiyette mesken türü refini `mesken_listesi` ile `gorunum: turler` üzerinden al.
3. **Hazırla.** Abonelik için kategori, cari, abone numarası ve fatura günü; sözleşme için cari, açıklama ve periyodik olup olmadığı; periyodik ise kategori, gün ve pozitif tutar (TL metni), kasa isteğe bağlı; muafiyet için kategori ve mesken türü gerekir. Güncellemede yalnız değişen alanları ver. Periyodik alanlar yalnız sözleşme periyodik ise düzenlenir.
4. **Önizleme ve etki.** Önizlemedeki önceki ve yeni değerleri göster. Muafiyette etkilenebilecek aday mesken sayılarını tesis ve blok düzeyinde ver. Bu sayı aday kayıttır, borç veya tahakkuk sonucu değildir, öyle anlatma. Abone numarası çıktıda gizlidir, kullanıcıya açıp yazma ve başka yerden okumaya çalışma.
5. **Ayrı onay.** Her kayıt kendi önizlemesi ve açık onayıyla ilerler, birini diğerinin onayı sayma. Periyodik sözleşmede `onay.tutar_dogrulama_gerekli` ise kullanıcının tutarı kendisinin yazmasını iste ve aynen `tutar_dogrulama` olarak ilet. Kullanıcının yerine yazma.
6. **Geri okuma.** Onaydan sonra sonuç ref'ini al ve `tesis_abonelikleri` veya `tesis_sozlesmeleri` ile kaydı yeniden oku. Tutar, kategori, cari, gün ve muafiyetin kategori ile mesken türünü istenenle karşılaştır. Farklıysa tamam deme, farkı bildir.

**Yapılmayanlar.** Muafiyette başlangıç veya bitiş tarihi, geriye dönük uygulama ya da sınırlı dönem yoktur. Böyle bir istek gelirse desteklenmediğini söyle, kayda tarih yazma veya açıklamaya tarih koyarak taklit etme. Silme, ana tesis açılışı, borçlandırma ve tahsilat bu akışın dışındadır. Bu araçlar mevcut borç veya tahakkuku değiştirmez.

*Örnek.* “Örnek Site aboneliğine elektrik faturası günü 15 ekle.” `tesis_abonelikleri` ile mevcut kaydı kontrol et, yoksa kategori ve cariyi okuma araçlarından seç, abone numarasını kullanıcıdan al. `tesis_abonelik_ekle_hazirla` önizlemesini (abone numarası gizli) göster, onaydan sonra `tesis_abonelikleri` ile kaydı ve fatura gününü denetle.

*Örnek.* “Bu muafiyet geçen yıldan itibaren geçerli olsun.” Muafiyet tarih desteklemez. Kullanıcıya bunu söyle, yalnız kategori ve mesken türü için güncellemeyi öner.
