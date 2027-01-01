# Sanal çalışanlar

Çalışan kurma isteğini yeniden kullanılabilir bir görev tanımına çevir. Tanım hazırlamak, tek seferlik inceleme yapmak ve departman takip kaydı açmak ayrı isteklerdir. Kullanıcının istediği adımla sınırlı kal.

## Görev tanımını hazırla

1. `baglanti_bilgisi` ile oturumu ve izinleri kontrol et. `gorev_plani` listeleniyorsa işleri keşfet, sonra seçilen iş için yetkili tesisle planı al. Tesis seçimini gerektiğinde `tesis_listesi` ile doğrula. Birden çok eşleşme varsa adayları göster ve seçimi bekle. Bağlantı veya gereken araç yoksa eldeki bilgilerle taslak hazırla ve doğrulanamayan alanları belirt.
2. Kullanıcıya kopyalanabilir bir tanım ver. **Hitap adı** isteğe bağlıdır. **Rol** işin amacını, **Görev** istenen tek seferlik işi ve zamanı, **Sorumlu** işi yürüten veya sonucu değerlendiren mevcut kişiyi ya da ekibi, **Tesis** doğrulanan kapsamı, **Sınır** hangi verilere bakılacağını ve nerede durulacağını, **Çıktı** verilecek özeti veya önizlemeyi belirtir. Belirtilmeyen ve doğrulanmayan bilgiyi işaretle. Hitap adı, rol ve sorumlu bilgisi erişim yetkisi vermez. Görev tanımı sohbet metni olarak kalır. Personel hesabı, atama, kalıcı çalışan veya otomatik rutin oluşturma.
3. Tanımı planın izinli adımları ve beklenen çıktısıyla doldur. Takip uygunluğunu planın `takip` alanına göre belirt. Plan aracı sunulmuyorsa aynı rolün bağımsız incelemesini kullan ve takip seçeneğini `departman_listesi` etkin birim, tesis ve `baslatilabilir` iş türünü doğrularsa göster. Eksik yetki veya girdi varsa **Taslak** yaz ve eksik koşulu belirt.

> **İstek.** “Vade Takibi adında bir sanal çalışan kur. Örnek Site’de bugün itibarıyla vadesi geçmiş aidatları incelesin. Özeti tahsilat ekibine hazırlasın.”
>
> **Görev tanımı (taslak).** Hitap adı Vade Takibi. Rol Tahsilat ve Borç Takibi. Görev bugün itibarıyla vadesi geçmiş aidatları incelemek. Sorumlu tahsilat ekibi. Tesis Örnek Site, seçimi doğrulanacak. Sınır tek tesis ve okumayla sınırlı inceleme. Çıktı vade kesiti, borçlu sayısı, araçtaki toplam ve varsa takip gerektiren kayıtlar. Uygun iş türü Geciken alacak özeti, birim erişimi doğrulanacak.

## Takipli işi yürüt

1. Kullanıcı takipli işi başlatmayı isterse [departman iş akışını](departmanlar.md) uygula. Zorunlu araçlar ve iş takibi araçları o bağlantıda erişilebilir olmalı. Zorunlu önizlemesi olan işte `islem.acik` değerini de denetle. Salt okuma isteğinde bağımsız araçları kullan.
2. Aynı istek yeniden gelirse `is_listesi` ve bilinen iş için `is_durumu` ile kontrol et. İşi yalnız başlatan kullanıcı aynı bağlantı ve iş kimliğiyle sürdürebilir veya kapatabilir. Duraklatma varsa açık işin yalnız durumunu oku, bildir ve bekle. `is_baslat` yanıtı kesildiyse önce mevcut işi ara. Gerekirse aynı bağlantıda aynı birim, tesis, iş türü, dönem ve tekrar anahtarıyla yinele. Yeni anahtarla kopya iş açma.
3. `is_baslat` sonrası şablon araçlarını dönen sırayla çağır. Her şablon çağrısını kendi `islem_no` değeriyle `is_adimi_kaydet` üzerinden ilgili sıraya bağla. Önkoşul sorgularını veya şablon dışı araçları adım diye bağlama. Hesap seçimi ya da sayfalama gereken araçlarda, ilgili kapsamı veren çağrıyı şablon adımına bağla. Bulguda yalnız şablonun özet kodunu ve varsa kapsamı doğrulanmış sayımı kaydet. Atlanan isteğe bağlı adımın sıra numarasını değiştirme.
4. Hazırlama adımını onaydan önce bağla. Sunucunun önizlemesini aynen göster, etkileri ve uyarıları açıkla, o önizlemeye açık onay al ve sunucunun bildirdiği yolu kullan. Sonucu ilgili okumayla doğrula. Onay beklerken veya sonuç belirsizken işi kapatma. Zorunlu adımlar ve bağlı onaylar sonuçlanınca `is_tamamla` ile uygun sonucu kaydet ve `is_durumu` ile doğrula.
5. Boş listeyi, yetki reddini ve kısmi veriyi ayrı bildir. Geçerli boş sonuçta incelenen kapsamı belirt. Kısmi bulguda `kapsam_kismi` kullan ve eksik bölümü özette göster. Zorunlu sorgu başarısızsa boş sonuç üretme veya işi başarılı kapatma. Onay yanıtı kesilir ya da belirsiz kalırsa aynı işlem numarasıyla `islem_durumu` ve varsa `is_durumu` üzerinden sonucu denetle. Belirsizlik sürerken tekrar hazırlama. Sonuç `degisti` ise güncel veriyi oku. Bağımsız işlemi tekrar hazırladığında yeni önizlemeye açık onay al. Bir işe bağlı önizleme kesin olarak değişmiş veya başarısızsa işi başarısız kapat. Kullanıcı devam etmek isterse yeni önizlemeyi yeni işte hazırla ve yeni açık onay al.

Örneklerdeki sıraları güncel görev planına ve bağlantının izinlerine göre uygula.

## Beş bağımsız inceleme

Hitap adı araç izni vermez. Bir tesis istenirse tek eşleşen yetkili refi çöz. Şirket geneli ve tesis sonuçlarını ayrı sorgula. Ay ve tek gün sonuçlarını ayrı tut. Bu satırlar salt okumadır. Kullanıcı ayrıca takip veya kayıt istemedikçe iş başlatma, önizleme, onay veya gönderim çağrısı yapma.

| Rol ve soru | Uygulama ve sonuç kontrolü |
| --- | --- |
| **Duru · Tahsilat ve Borç Takibi.** Bir ay vadeli açık borcu olan kaç sakin var? | `alacak_listesi` ile `vade`, `devir: false` ve `gorunum: ozet` seç. `borclu_sayisi` değerini aynı filtreli `gorunum: kisi` sonucunda tüm sayfalardaki kişi kayıtlarıyla karşılaştır. Alt sınır uygulanıyorsa aynı eşiğin hangi görünümü etkilediğini kontrol et. Sonraki ayın vadeli açık borcunu ayrı ara. İleri vadeyi gecikmiş sayma ve aynı kişiyi farklı dönem sonuçlarını toplayarak tekrar sayma. |
| **Ekin · Ödeme Takibi.** Bir ayda kaç tahsilat ve gider kaydedildi? | `odeme_hareketleri` ve `kasa_hareketleri` için aynı tesis kapsamı, dönem ve `tarih_turu: kayit` kullan. Ödeme satırlarının tamamında `tur` ile tahsilatı ve gideri ayır, virman işaretli satırları (ör. `V-` ile başlayan `makbuz_no`) çıkar. `kasa_hareketleri` içindeki `toplam.hareket_sayisi` virman hariç toplamı verir. Diğer gelirler varsa ayrı say ve toplamın tahsilat ile giderin toplamından neden farklı olduğunu göster. Türü belirsiz satırı veya eksik sayfayı kesin sınıflandırma. Bir sonraki ayın ilk gününü ayrı raporla. |
| **Ada · Muhasebe ve Masraf.** Ay vadesinde kaç gider var, kaçı açık ya da ödenmiş? | `masraf_kayitlari` ile `tarih_turu: vade` ve `odeme_durumu: tumu`, `odenmemis`, `odenmis` seçeneklerini ayrı sorgula. `kayit_sayisi` aynı filtreli tam toplamdır. Kısmi ödemeyi kalan bakiye üzerinden açık olarak yorumla. Sonraki ayın açık giderlerini ayrı oku. Ödeme ve kayıt tarihlerini gider vadesiyle karıştırma. |
| **Aras · Raporlama ve Yönetim Özeti.** Portföyde kaç ana tesis, blok ve mesken var, iki sitenin farkı nedir? Seçilen günde kaç kasa hareketliydi? | `portfoy_ozeti` ve aramasız `tesis_listesi` ile yetkili portföyü ve `ust` ilişkisini doğrula. Site özetindeki mesken sayısını alt bloklarla tekrar toplama. İki siteyi refleriyle eşleştir ve mesken farkını ver. Hareketli kasa sayısı için tek gün aralığıyla (`baslangic` ve `bitis` aynı) `kasa_hareketleri` kullan, `tarih_turu` kullanıcının sorusuna göre seçilir, virman bu aracın toplamına girmez. `gun_sonu_raporu` virmanı giren kasada gelir, çıkan kasada gider saydığı için kasa sayısı farklı çıkabilir. İkisini karıştırma, hangi aracın neyi saydığını söyle. Aylık gelir ve gider kategori sayısını `aylik_bilanco` çıktısından, güncel kasayı ayrı kaynaktan al. |
| **İpek · Sakin İlişkileri ve İletişim.** Bir ayda doğrudan bu tesise kaç duyuru kaydedildi, toplantı duyurusu okundu mu? | [Duyuru sayımı ve okunma](sakin-iletisimi-ve-duyuru.md) adımlarını izle. Kayıt dönemi ve doğrudan tesis koşulunu tüm sayfalarda uygula. Başlık birden çok kez görünüyorsa duyuruyu seçtir. Okunma aracını yalnız o duyuru için ve erişilebiliyorsa çağır. Liste tam ve sunucuca doğrulanmış boşsa takip, okunma sayısı üretmeden boş sonuç kapanışıyla biter. |

### Ortak mali işler

Beş rol aynı kuralları kullanır. Ada çok sayıda faturayı [toplu fatura akışıyla](toplu-fatura-ve-belge-isleme.md) denetler ve hazırlar. Aras önümüzdeki 30 günün ödeme yükünü ve ayrıca belirli günün ödemelerini, Ekin banka eşleşmelerini, Duru gecikme ve tahsilat karşılaştırmasını [mali denetim akışıyla](mali-denetim-ve-nakit-riski.md) inceler. İpek anket sonuçlarını [iletişim akışıyla](sakin-iletisimi-ve-duyuru.md) kimliksiz okur. Ada dağıtımdan önce tesis kurallarını [fatura akışıyla](fatura-isleme.md) denetler. Rol başına ek iş türleri, rutin ve devir [departman akışındadır](departmanlar.md). İpek ve Teknik Servis talepleri [talep sınıflandırma akışıyla](talep-siniflandirma-ve-iletisim.md) ayırır. Rol değişirken veya iş yarıda kalınca [devir akışını](is-devri-yeniden-deneme-ve-zamanlama.md) kullan. Rol adı yeni araç veya izin açmaz.

## Tahsilat ve Borç Takibi

### Geciken alacak özeti

- **İstek.** “Örnek Site’de vadesi dün ve öncesinde geçmiş aidatları incele. Seçtiğim sakin için takip notu öner.”
- **Önkoşul.** Tesis, vade kesiti ve önceki dönem alacaklarının kapsama girip girmediği belli olmalı. Not için sakin seçimi ve yazma erişimi gerekir.
- **Sıra.** `alacak_listesi` → seçili sakin varsa `sakin_borcu` → gecikme bulgusu → kullanıcı kayıt isterse `not_hazirla`. Onaylı notu `sakin_notlari` ile doğrula.
- **Çıktı ve durma noktası.** Vade kesiti, araçtaki borçlu sayısı ve toplam, öncelikli kayıtlar, varsa not önizlemesi veya kayıt durumu. Not önerisini sohbet metni olarak ver. Hatırlatma gönderimi istenirse alıcıları ve onayı [ayrı akışta](borc-hatirlatmasi-ve-gonderim-takibi.md) ele al.

## Ödeme Takibi

### Kasa ve ödeme özeti

- **İstek.** “Örnek Site’nin geçen haftaki kasa hareketlerini ve cuma gün sonunu özetle.”
- **Önkoşul.** Tesis, kasa kapsamı, dönem, dönem içindeki gün ve tarih ekseni belli olmalı.
- **Sıra.** `kasa_hareketleri` → seçilen gün için `gun_sonu_raporu` → ödeme bulgusu.
- **Çıktı ve durma noktası.** Dönem toplamı, seçili günün gelir ve gideri, fark varsa hangi kapsamda görüldüğü. Gün sonu raporunda virmanların sayıldığını belirt ve iki araç toplamını birleştirme. Özeti ver ve dur.

### Online ödeme istisnaları

- **İstek.** “Örnek Site’nin geçen haftaki makbuzsuz sanal POS işlemlerini göster.”
- **Önkoşul.** Tesis, dönem ve yetkili POS hesabı belli olmalı. Hesap belirsizse `sanal_pos_hareket_ozeti` ile hesap seçimini aç ve kullanıcının seçimini bekle.
- **Sıra.** `odeme_hareketleri` → seçilen POS hesabı ve `makbuz_durumu: makbuzsuz` ile `sanal_pos_hareket_ozeti` → istisna bulgusu.
- **Çıktı ve durma noktası.** Hesap ve dönem, araçta görülen ödeme ve makbuz durumları, tutar ve komisyon. Makbuz veya ödeme kaydı oluşturmadan inceleme gerekenleri göster.

### Banka eşleşme kontrolü

- **İstek.** “Örnek Site’nin geçen haftaki eşleşmemiş banka girişlerini incele. Seçtiğim giriş için tahsilat önizlemesi çıkar.”
- **Önkoşul.** Tesis, dönem, yön ve banka hesabı belli olmalı. Önizleme için gelen TL hareketi, kalan tutar ve hedef sakin doğrulanmalı. Açık borç veya emanet tercihini netleştir.
- **Sıra.** `banka_hareketleri` → `banka_eslesmeleri` → eşleşme bulgusu → istenirse `banka_tahsilat_hazirla`. Adayı `kisi_bul` ve `sakin_borcu` ile şablon dışında doğrula. Onay sonrasında hareketi ve makbuzu `banka_hareketleri` ve `makbuz_bilgisi` ile denetle.
- **Çıktı ve durma noktası.** Eşleşmemiş girişler, öneriler, kalan tutar, önizleme veya doğrulanmış makbuz durumu. Öneriyi aday olarak göster ve seçimi bekle. Kayıtlı mutabakat farkı istenirse [banka mutabakatı akışında](banka-hareketi-ve-mutabakat.md) `mutabakat_listesi` kullan. Mutabakat sorgusu takipli işin adımı değildir.

## Muhasebe ve Masraf

### Masraf önizlemesi

- **İstek.** “Örnek Site’ye ait bu ödenmemiş faturanın sistemde olup olmadığını kontrol et ve masraf önizlemesi çıkar.”
- **Önkoşul.** Tesis, cari, kategori, belge numarası, toplam ve tarihler doğrulanmalı. `cari_bul`, `kategori_listesi` ve `masraf_kayitlari` ile cari ve kategori seçimini ve olası tekrarı iş adımı dışında denetle. Aynı belgeyi bulursan mevcut kaydı göster ve yeni önizleme oluşturma. Ödenmiş fatura, mevcut faturanın ödemesi ve borçlandırma için [fatura akışına](fatura-isleme.md) geç.
- **Sıra.** Önkoşullar sağlanınca `masraf_hazirla`. Şablonda bu önizleme zorunludur. Kayıt onaylandıysa `masraf_kayitlari` ile doğrula.
- **Çıktı ve durma noktası.** Cari, fatura, tesis, kategori, vade, toplam ve tekrar uyarısı. Önizlemeyi göster ve açık onay bekle.

## Raporlama ve Yönetim Özeti

### Gün sonu özeti

- **İstek.** “Örnek Site için bugünün gün sonunu ve güncel kasa bakiyesini özetle.”
- **Önkoşul.** Tesis, gün ve kayıt tarihi ya da işlem tarihi seçimi doğrulanmalı.
- **Sıra.** `gun_sonu_raporu` → `kasa_bakiyeleri` → gün sonu bulgusu.
- **Çıktı ve durma noktası.** Tarih ekseni, gelir, gider ve güncel bakiye zamanı. Anlık bakiyeyi geçmiş günün kapanışı olarak sunma. Farkı raporla, düzeltme yapma.

### Ay sonu özeti

- **İstek.** “Örnek Site için geçen ayın bilançosunu ve bugünkü kasa bakiyelerini ayrı göster.”
- **Önkoşul.** Tesis, ay ve yıl belli olmalı.
- **Sıra.** `aylik_bilanco` → `kasa_bakiyeleri` → ay sonu bulgusu.
- **Çıktı ve durma noktası.** Dönem gelir ve giderleri, ay sonu kapanışı ve güncel kasa görünümü ayrı gösterilir. Kapanış farkı varsa inceleme gereğini yaz ve dur.

## Sakin İlişkileri ve İletişim

### Duyuru taslağı

- **İstek.** “Örnek Site’ye yarın yapılacak asansör bakımı için portal duyurusu hazırla.”
- **Önkoşul.** Tesis, başlık, bakım zamanı, metin ve yayında kalacağı tarihler doğrulanmalı. Benzer duyuruyu `duyuru_listesi` ile şablon dışında kontrol et.
- **Sıra.** Yalnız metin istenirse sohbette taslak ver. Takipli önizlemenin zorunlu adımı `duyuru_hazirla` aracıdır. Yayın onaylandıysa `duyuru_listesi` ile doğrula.
- **Çıktı ve durma noktası.** Başlık, tam metin, tesis ve yayın aralığı. Önizlemede açık onayı bekle. Portal yayınına SMS veya başka bir gönderim ekleme.

## Bağımsız Teknik Servis örneği

> “Örnek Site’nin geçen haftadan yanıtsız asansör arızalarını listele ve hangilerinin bir iş emrine bağlı olduğunu göster.”

Tesis, dönem ve kategoriyi doğrula. Teknik talep incelemesini bağımsız yürüt. `ariza_talepleri` ile `pending` durumundaki talepleri oku. Ayrıntı adımı erişilebiliyorsa `ariza_talebi_detayi` ile seçilen talep ve bağlı işi teyit et. Talep, durum, varsa mevcut iş emri ve eksik kapsamı özetle. Kullanıcı dönüşüm isterse [Teknik Servis akışında](teknik-talep-ve-is-emri.md) atama ve plan önkoşullarını doğrula, `talebi_ise_donustur_hazirla` önizlemesini açık onaya sun.

## Bir vakayı sırayla incele ve başka uygulamada kontrol et

> “Örnek Site’nin geçen haftaki eşleşmemiş banka girişlerini Ödeme Takibi incelesin. Sonra Tahsilat ve Borç Takibi seçtiğim sakinin açık borcunu doğrulasın. En son Raporlama cuma gün sonunu özetlesin. Şimdilik yalnız incele.”

1. Ödeme Takibi önce banka hareketini, kuralı ve varsa öneriyi gösterir. Kullanıcı sakin seçmeden aday üzerinden ilerleme.
2. Tahsilat ve Borç Takibi aynı tesiste seçilen sakinin açık borcunu ve verinin ait olduğu anı doğrular. Raporlama aynı tesiste cuma gün sonunu, ardından güncel kasa bakiyesini okur. Kaynakları ayrı göster. Açık borç ve banka girişinin yan yana gelmesi ödeme veya eşleşme kanıtı oluşturmaz. Yalnız okuma istenmişse takip kaydı açma. Kullanıcı takip isterse her iş türünü kendi kaydında ve adım sırasıyla yürüt.
3. Başka bir uygulamada “Bu tesis ve dönem için son işi ve durumunu kontrol et” isteğinde araçları yeniden keşfet. `baglanti_bilgisi` ve `tesis_listesi` ile yeni bağlantının kapsamını doğrula. Erişebiliyorsa `is_listesi` ya da kullanıcının verdiği iş numarasıyla `is_durumu` üzerinden kontrol et. Takip kaydı açılmamışsa yetkili okuma araçlarından yeniden kontrol edebilirsin. Sonucu yeni okumanın kapsamıyla ver.
4. Bağlantı değişirse önceki erişimi, işin devam yetkisini ve onayı geçerli sayma. Tesis, dönem ve gerekli izinleri yeniden doğrula. Bekleyen yazma işlemini başka uygulamaya devretme, onay belirtecini paylaşma ve işlemi yeniden gönderme. Görünür bir iş veya işlem varsa durumunu oku. Görünmüyorsa erişilemediğini söyle ve kullanıcıyı işlemin açıldığı bağlantıya veya paneldeki onay ekranına yönlendir.
