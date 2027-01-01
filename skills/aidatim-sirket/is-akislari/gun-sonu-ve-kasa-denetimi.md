# Gün sonu ve kasa denetimi

Bir günün kasa hareketlerini doğrularken veya farkın kaynağını incelerken.

## Gün sonu ve ayrıntı

1. Tesis, kasa, gün ve gerekirse kayıt/işlem tarihi ayrımını doğrula.
2. `gun_sonu_raporu` ile gün özetini, `kasa_bakiyeleri` ile güncel bakiyeyi oku. Anlık bakiyeyi geçmiş günün kapanışıyla karıştırma.
3. Kasa ve gün bazında hareket toplamı (virman hariç) için `kasa_hareketleri`, tek tek kasa ve banka kayıtları ve makbuz numaraları için `odeme_hareketleri` kullan. İkisi ve `gun_sonu_raporu` farklı şey sayar, birini ötekinin yerine koyma. Tek günde `baslangic` ve `bitis` aynı gün olur, `tarih_turu` kullanıcının sorusuna göre (`islem` ya da `kayit`) seçilir. `makbuz_bilgisi` ile seçili makbuzun kalemlerini ve iptal bilgisini denetle.
4. Virman için `kasa_hareket_detaylari` ve `harici_kasa_hareketleri`, defter satırları için `isletme_defteri` kullan.
5. Gelir, gider, devir ve kapanıştan araçta gelenleri göster. İncelenecek satırları, kaynak referansını ve tarih eksenini yaz.

## Makbuz denetimi

- İptal kayıtları sorulursa `iptal_edilen_makbuzlar` ile dönem ve tesis kapsamını doğrula, yetkili makbuzu `makbuz_bilgisi` ile kontrol et. Kasa hareketinde satır bulunmamasını iptal kanıtı olarak kullanma.
- Yazdırılması beklenen makbuzları `makbuz_yazdirma_kuyrugu` ile oku. Kuyruk kaydı makbuzun yazdırıldığı veya sakine ulaştığı anlamına gelmez. Yazdırma, gönderim veya iptal istenirse paneldeki ilgili işlemi göster.

## Özet ve düzeltme

- Bugünkü panel kartı, son hareketler veya banka bağlantı durumu için `panel_mali_ozeti` kullan. Vade takvimi için `takvim`, portföy dağılımı için `portfoy_kasa_dagilimi`, paneldeki son ödeme bildirimleri için `odeme_bildirimleri` kullan.
- `sirket_sistem_durumu` şirket genelini yalnız uygun hesap yetkisiyle verir. Tesisle sınırlı özet için `portfoy_ozeti` kullan.
- Kullanıcı harici gelir, gider veya virman kaydı isterse `kasa_hareketi_hazirla` ile kasaları, her tesisin tutarını, toplamı ve bakiye etkisini göster. Açık onaydan sonra `harici_kasa_hareketleri` ile doğrula.
- Banka hareketi ve kayıt farkı için [banka-hareketi-ve-mutabakat.md](banka-hareketi-ve-mutabakat.md) akışını kullan.
