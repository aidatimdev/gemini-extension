# Cari ve tedarikçi ödemeleri

Bir tedarikçi borcunu, daha önce yapılmış ödemeyi veya giden banka hareketini incelerken.

## Borç ve hareketi bul

1. `cari_listesi` ile cari refini, `tesis_listesi` ile doğru tesisi doğrula.
2. `cari_ozet_ekstresi` ile bakiyeyi, `cari_odeme_hareketleri` aracında borç sekmesiyle açık faturaları getir. Tarih aralıklı hareket ve devir için `cari_ekstresi` kullan. Tesisin geneli için `tesis_tedarikci_borclari` veya `odenecek_faturalar` kullan.
3. Kayıtlı abonelikleri incelerken `tesis_abonelikleri` ile tek tesis ve aboneliği doğrula. `abonelik_borcu` ile kayıtlı cari, kategori ve fatura gününü oku. Sağlayıcının güncel borcu için paneldeki abonelik akışını kullan.

Cari kartının kendisinde (unvan, telefon, e-posta, adres) veya tek bir açık masrafta ya da tahakkukta yanlış bir değer varsa [mali düzeltmeler akışını](mali-duzeltmeler.md) izle. Ödeme ve mahsup düzeltmesi değildir.

## Ödeme kaydını hazırla

1. Açık faturaların reflerini ve yapılmış ödemenin tutarını ve tarihini doğrula. Kasayı `kasa_bakiyeleri` ile doğrula.
2. Bankayla bağlanacaksa `banka_hareketleri` aracında giden TL hareketini ve kalanını seç. Ödeme tarihi hareketin işlem günüyle uyuşmalıdır.
3. `cari_odeme_hazirla` ile vade sırasındaki mahsup, her kalemin kalanı, kasa etkisi ve varsa banka hareketi kalanını göster.
4. Açık onaydan sonra `cari_odeme_hareketleri` ödeme sekmesinde veya `cari_ozet_ekstresi` ile kaydı doğrula. Banka bağlantısını hareket listesinde denetle. Makbuz numarası varsa `makbuz_bilgisi` ile ayrıntıyı aç.

Yeni faturayla birlikte ödeme kaydı için [fatura-isleme.md](fatura-isleme.md) akışını izle.

Birden çok abonelik ödemesi bir tabloda geliyorsa (abone numarası, tutar, fatura ve ödeme tarihi, ortak kasa) tek tek `cari_odeme_hazirla` çağırma. [toplu fatura ve belge işleme](toplu-fatura-ve-belge-isleme.md) rehberinin “Tablodan aktarım” bölümündeki `abonelik_odeme_aktarimi_hazirla` akışını izle. Bu kayıt Aidatım defterindedir, sağlayıcıya ödeme göndermez. Mevcut bir giderin ödemesi ile yeni gider girişini karıştırma.
