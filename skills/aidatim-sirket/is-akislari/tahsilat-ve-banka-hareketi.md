# Tahsilat ve banka hareketi

Alınmış bir ödemeyi borca veya emanet bakiyesine işlerken.

## Tahsilat girme

1. `kisi_bul` ile sakini ve tesisini doğrula. Aday birden fazlaysa seçim bekle.
2. `sakin_borcu` ile açık kalemleri, güncel gecikme zammını ve toplamı al. İcradaki kalemi seçme.
3. Alınan tutarı doğrula. `kasa_bakiyeleri` ile uygun kasayı seçtir.
4. İşleme uygun önizlemeyi hazırla.

| Durum | Araç |
| --- | --- |
| Ödeme seçilen açık kalemleri tamamen kapatıyor | `tahsilat_hazirla` |
| Ödeme açık bir borcun bir bölümünü kapatıyor | `kismi_tahsilat_hazirla` ve tek borç refi |
| Ödemenin tamamı emanet bakiyesine alınacak | `emanete_tahsilat_hazirla` |
| Ödeme bir banka hareketinden geldi | `banka_tahsilat_hazirla` ve hareket refi |

5. Kişi, mesken, kasa, tarih, ana para, gecikme zammı, kalan borç veya emanet payını önizlemeden göster. Açık onaydan sonra sunucunun bildirdiği onay aracını kullan.
6. Makbuz numarası dönünce `makbuz_bilgisi` ile denetle ve panel bağlantısını paylaş. `makbuz_yazdirma_kuyrugu` mevcut kuyruğu okur. Yazdırma ve makbuz gönderimi panelden yapılır.

## Emanet ve banka ayrıntısı

- Tesis emanet bakiyesi için `emanet_raporu`, gelecek vadelerden alınmış tahsilat için `erken_tahsilat_raporu` kullan. Mevcut emanetin mahsup edilebilir kalemlerini `emanet_mahsup_onizlemesi` ile göster. Mahsup yazımı ve geçmiş tarihli tahsilat için paneli kullan.
- Gelen hareketi manuel tahsilata dönüştürme. [banka-hareketi-ve-mutabakat.md](banka-hareketi-ve-mutabakat.md) akışında kalan tutarı ve hareket bağlantısını koru. Otomatik tahsilat kuralı eklemek veya değiştirmek tahsilat değildir, aynı belgedeki eşleşme akışıyla yapılır. Hareket işlenmişse ikinci tahsilat hazırlama.
- Makbuz tutarı ile dağılım veya banka hareketi arasındaki açık farkı tahsilat araçlarıyla değil, aynı belgedeki mutabakat akışıyla çöz.
- Geçmiş tahsilat için `sakin_odemeleri` ve `sakin_bakiye_hareketleri` kullan. Makbuzun iptal durumunu `makbuz_bilgisi` ile denetle.
