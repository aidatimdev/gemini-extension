# İcra ve hukuk dosyası takibi

Hukuk ekranındaki alacak adaylarını veya açılmış dosyayı okurken.

## Aday alacak

1. Tesis ve vade aralığını doğrula. Bir sakin istenmişse `kisi_bul` ile seç.
2. `icraya_musait_alacaklar` ile adayları aç. Kişi verilirse aday borç kalemlerini, verilmezse sakin bazında araç toplamlarını göster.
3. Kapsamı, vade ölçütünü ve varsa eksik alanı belirt. Adayı açılmış dosya olarak sunma.

## Açılmış dosya

1. `icra_dosyalari` ile tesis, açılış dönemi, kişi veya dosya durumunu süz. İstenen dosyayı seç.
2. `icra_dosyasi_detayi` aracına kişi ve dosya refini birlikte ver.
3. Dosya durumunu ve kaynakta görünen açık, ödenmiş ve ayrılmış kalemleri ayrı göster. Tutar ve gecikme zammını araçtan al.

## Avukat seçimi

`icra_avukatlari` ile (`hukuk:oku`) panelin seçilebilir hesap içi avukat kayıtlarını ara. İsteğe bağlı `arama` ve `sayfa` alır. Her satır `cari:<id>` referansı ve maskeli ad verir. Avukatı adıyla seçtirirken birden çok eşleşme varsa kullanıcıya sor, ilkini varsayma. Listede olmayan avukat eklenemez, yeni cari açmak panel işidir.

## Dosya bilgisini güncelleme

Kullanıcı açık bir dosyanın bilgisini değiştirmek isterse `icra_dosyasi_guncelle_hazirla` sunulduğunda kullan. Bu araç `hukuk:yaz` ve panelde hukuk işlem izni ister, yetkisi olmayan bağlantıda hazırlama başarısız olur. Tek kayıt içindir ve ayrı MCP açık onayı gerekir.

1. `icra_dosyalari` ve `icra_dosyasi_detayi` ile dosyayı seç. `dosya` değeri `icra:<id>` biçimindedir, tesis biliniyorsa `tesis` ver.
2. Değişecek alanlar: `dosya_no`, `dosya_tarihi`, `avukat` (`cari:<id>`, `icra_avukatlari` sonucundan), `aciklama`, `online_odeme`. En az biri gerekir, verilmeyen alan değişmez.
3. Araç yalnız panelde açık (`Durum=1`) dosyayı kabul eder ve tesisi, sakini ve avukatı güncel durumda yeniden doğrular. Önizlemede önceki ve sonraki değerleri göster. `online_odeme` değişiyorsa sakinin ödeme erişimini etkilediğini uyarıdan aktar ve kullanıcıya söyle.
4. Kullanıcının açık onayını bekle, onayla çalıştır. Araç panelin mevcut güncelleme yolunu kullanır ve kaydı geri okur. Geri okunan değerleri önizlemeyle karşılaştır, uyuşmuyorsa tamam deme.
5. Önizleme kilitli durum özeti taşıyabilir. Özeti aynen aktar, kilidi kaldırmaya veya başka araçla aşmaya çalışma.

Değişmeyen sınırlar: resmî gönderim, dosyayı kapatma, durum değiştirme, kalem ekleme, silme ve çıktı işlemleri MCP'de yoktur. Bunlar için Hukuk ekranını göster.

Bu akışta okuma araçları yalnız okur. Yazan tek araç yukarıdaki alan güncellemesidir. Dosya açma, kalem ekleme, durum değiştirme ve çıktı işlemleri için Hukuk ekranını kullan.
