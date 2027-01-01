# Banka hareketi ve mutabakat

Banka ekstresindeki girişleri, çıkışları ve eşleşme durumunu incelerken.

## Ekstre ve eşleşme

1. Tesis, banka hesabı, dönem ve yönü doğrula. Hesap seçimi gerekiyorsa `banka_hareketleri` ile hesapları getir ve seçilen hesapla hareketleri aç.
2. Hareketin yönünü, tutarını, kalanını, eşleşme durumunu ve Asistan Önerisi'ni göster. Önerilen kişiyi kesin eşleşme olarak sunma.
3. Kayıtlı kurallar için `banka_eslesmeleri`, otomatik işlem sonucu için `banka_otomatik_islem_raporu` kullan. Yetkili hesapta `mutabakat_listesi` ile makbuz ve tahakkuk farklarını oku. Bu listenin kayıt zamanını, ekstreden seçilen dönemle karıştırma.
4. Kayıtlı makbuzu `makbuz_bilgisi` ile aç. İptal durumunu gerekiyorsa `iptal_edilen_makbuzlar` üzerinden doğrula.

## Gelen veya giden hareketi işleme

1. Gelen TL hareketinde refi ve kalan tutarı al. `kisi_bul` ile adayı teyit et, `sakin_borcu` ile tek açık borcu seç. Borçsuz veya artan tutarın emanete ayrılmasını kullanıcı belirler.
2. `banka_tahsilat_hazirla` ile hareketin kendi kasasında önizle. Tarih, tutar, kalan, seçilen borç, dağılım ve emanet payını göster.
3. Açık onaydan sonra hareketi `banka_hareketleri`, dönen makbuz numarasını `makbuz_bilgisi` ile denetle.
4. Giden TL hareketini mevcut açık cari faturasına bağlamak için [cari-ve-tedarikci-odemeleri.md](cari-ve-tedarikci-odemeleri.md) akışını izle.

## Eşleşme kuralı ekleme, değiştirme, açma ve kapatma

Kural, sonraki hareketlerin hangi kişiye veya cariye bağlanacağını belirler. Mevcut hareketi tahsil etmez ve otomatik işlemi tek başına çalıştırmaz. Otomatik tahsilatı başlatmak ya da kapatmak bu akışta yoktur. Hareket zaten işlendiyse ikinci kayıt açma, önce `banka_otomatik_islem_raporu` ve `makbuz_bilgisi` ile sonucu oku.

1. Kaynak hareketi `banka_hareketleri` ile bul. Mevcut kuralı `banka_eslesmeleri` ile aç. Kural her zaman bir banka hesabına ve bir kaynak harekete bağlıdır, bilgi sunucuda hareketten alınır.
2. Yeni kural veya düzenleme için `banka_eslesmesi_kaydet_hazirla` kullan. Girdi hareket ve `anahtar_turu` (`iban` veya `kimlik`). Gelen harekette `kisi`, giden harekette `cari`, `tesis` ve `kategori` seç. Düzenlemede mevcut `banka_eslesmesi` refini de ver. Hedefi `kisi_bul` veya cari aramasıyla teyit et, aday birden fazlaysa seçim bekle.
3. Açma veya kapatma için `banka_eslesmesi_durum_hazirla` kullan. Girdi hareket, eşleşme ve `durum` (`onayli` veya `pasif`). Tek kural işlenir.
4. Önizlemeden önceki ve sonraki hedefi, kaynak hareketi, yönü, tutarı ve otomatik işlem ayarının açık olup olmadığını göster. Bu değişiklik sonraki eşleştirmeleri etkileyebilir, geçmiş makbuzları değiştirmez. Açık onaydan sonra sunucunun bildirdiği onay aracını kullan.
5. Yanıtı `banka_eslesmeleri` ile oku ve kuralın durumunu, hedefini ve tesisini kanıttan teyit et. Onay gelmeden veya sonuç doğrulanmadan tamamlandı deme.

Araçlar `odeme:yaz` ve vezne yetkisi ister. Aynı ya da çakışan kural, hedefin yönle uyuşmaması, erişilemeyen hedef, değişiklik olmaması, kaynağın kuralı yönetmeye uygun olmaması ve çok sayıda ilişkili kural reddedilir. Reddi nedeniyle açıkla, başka hareket veya hedefle deneme. Çakışan kuralı önce kapatmak ya da düzenlemek gerekir.

## Mutabakat farkını çözme

1. `mutabakat_listesi` ile yetkili hesapta açık kaydı bul. Kayıt tek, açık ve güncel olmalıdır.
2. Makbuzu `makbuz_bilgisi` ile ve bağlı hareketi `banka_hareketleri` ile oku. Yeni asıl tutarı kullanıcıdan al, tahmin etme.
3. `mutabakat_farki_kapat_hazirla` kullan. Girdi `mutabakat` ve `tutar`. Yeni tutar makbuzun dağılım ve emanet toplamına eşit olmalıdır. Önizlemede makbuzun önceki ve sonraki tutarını, farkı, bağlı borçları ve varsa kaynak banka hareketini göster.
4. Açık onaydan sonra sunucunun bildirdiği onay aracını kullan. Sonra `mutabakat_listesi` ve `makbuz_bilgisi` ile farkın kapandığını teyit et.

Bu işlem hesap yetkilisi ve `odeme:yaz` ister. Kaynağı veya muhasebe etkisi doğrulanamayan, POS ya da başka bağlantısı olan, birden fazla kişiye veya çok sayıda borca bağlı, tutarı dağılıma uymayan ya da banka hareketiyle tek ve manuel makbuz olarak eşleşmeyen kayıt reddedilir. Bu durumda paneli kullanacağını söyle.

## Yanıt

Gerçek IBAN, kimlik numarası ve banka bağlantı bilgisini yazma. Kişiyi ve hareketi ref ile, tutarı ve tarihi kısa anlat. Örnek: "Ali Örnek için kural önizlendi: gelen hareket, Örnek Site, onaylı. Sonraki eşleştirmeleri etkileyebilir. Onaylıyor musunuz?" Sonuç: "Kural kaydedildi ve listede onaylı görünüyor."

Banka eşitlemesini başlatma, giden hareketten yeni gider açma ve otomatik işlem ayarını değiştirme için paneli kullan.
