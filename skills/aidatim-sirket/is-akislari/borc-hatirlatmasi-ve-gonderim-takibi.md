# Borç hatırlatması ve gönderim takibi

Yetkili sakinlere borç hatırlatması hazırlarken veya geçmişi incelerken.

## Alıcı, metin ve onay

1. Kayıtlı liste için `kayitli_alacak_listeleri` aracından liste refini al. Serbest seçimde tesisleri, sakinleri, kategori ve vade ölçütünü netleştir. Kayıtlı listeyle serbest borç filtrelerini birleştirme.
2. Kullanıcının kanalını ve mesajını doğrula. Şablon istenirse `mesaj_sablonlari` ile bul. Kişiye özel borç için `[Borc]` kullan. Toplu metne sabit borç tutarı ekleme.
3. `mesaj_alicilari_onizlemesi` ile aynı hedef ve içerik için alıcıları aç. Hariç kalma nedenlerini, kanal sayılarını ve SMS kredi hesabını göster. Borçlu sayısını gönderilebilir alıcı sayısı olarak sunma.
4. Aynı seçim ve dönen önizleme kimliğiyle kayıtlı liste için `alacak_listesi_mesaji_hazirla`, serbest seçim için `toplu_mesaj_hazirla` kullan.
5. Hazırlanan metni, tesisleri, alıcı sayısını, kanalları, dış etkiyi ve SMS kredi üst sınırını göster. Açık onaydan sonra bildirilen onay aracını çağır.

## Sonucu izle

1. `islem_durumu` üzerinden kuyruk kaydını denetle. Kuyruk durumunu ve alıcıya ulaşıp ulaşmadığını ayrı söyle.
2. Ulaşma durumunu seçilen kanalın `sms_gonderim_raporu`, `eposta_gonderim_raporu` veya `bildirim_gonderim_raporu` sonucundan oku. Gönderim refi ve kanal kaydı bağlanamıyorsa mesajın kişiye ulaştığının doğrulanamadığını söyle.
3. Paneldeki kayıtlı liste çalışmalarını `alacak_gonderim_kayitlari` ile, mevcut planı `alacak_gonderim_planlari` ile incele. Zamanlama kararları panelde verilir.
4. `degisti` için yeni alıcı önizlemesi ve onay al. `sonuc_belirsiz` ise aynı işlem ve kuyruk refini izle. Yeniden gönderme.
