# Malik değişikliği ve sakin hareketleri

Bir meskenin sahibi değiştiğinde, yeni kiracı girdiğinde, bir sakin taşındığında ya da iletişim bilgisi güncellenecekken.

Bu işlerde kimlik numarası, vergi numarası ve tapu bilgisi istenmez ve hiçbir araca verilmez. Kullanıcı kendiliğinden yazarsa kullanma; bu bilgilerin Aidatım panelinden girileceğini söyle.

## Hangi iş, hangi araç

| Durum | Araç |
| --- | --- |
| Mesken satıldı ya da devredildi; kat maliki değişiyor | `malik_degisikligi_hazirla` |
| Meskene yeni kiracı girdi | `sakin_hazirla` (rol: kiracı) |
| Maliki kayıtlı olmayan meskene malik ekleniyor | `sakin_hazirla` (rol: kat maliki) |
| Sakin taşındı ya da taşınacak | `sakin_guncelle_hazirla` (çıkış tarihi) |
| Telefon ya da e-posta değişti | `sakin_guncelle_hazirla` |

## Malik değişikliği

1. `mesken_karti` ile meskenin mevcut malikini ve varsa kiracısını göster; doğru mesken olduğunu kullanıcıyla teyit et.
2. Kullanıcıya sor: yeni malikin adı soyadı ve **devir tarihi**. Telefon ve e-posta isteğe bağlıdır. Devir tarihini tahmin etme.
3. `malik_degisikligi_hazirla` ile önizleme hazırla.
4. Önizlemeden şunları söyle:
   - Eski malikin çıkış tarihi devir gününden bir gün öncesi olur.
   - Eski malikin açık borcu varsa sayısı ve tutarı. **Borç eski malikte kalır**; devir gününden sonraki borçlar yeni malike yazılır.
   - Meskendeki kiracı kaydı değişmez.
5. Açık onaydan sonra onay aracını çağır.

Meskende birden çok malik (pay ortaklığı) varsa araç işlemi kabul etmez; bu durum panelden yapılır.

## Yeni kiracı

1. `mesken_karti` ile meskende oturan kiracı olup olmadığına bak.
2. Kullanıcıya sor: ad soyad, **giriş tarihi**; isteğe bağlı telefon, e-posta ve biliniyorsa çıkış tarihi.
3. `sakin_hazirla` ile önizleme hazırla.
4. Meskende bir kiracı varsa yeni kiracı onun yerine geçer: önizleme önceki kiracının yeni çıkış tarihini gösterir. Bunu kullanıcıya açıkça söyle. İki kiracının birlikte oturması panelden kaydedilir.
5. "Olası tekrar" uyarısı varsa (aynı ad ya da telefonla kayıt) belirt.
6. Açık onaydan sonra onay aracını çağır.

## Taşınma ve bilgi güncelleme

1. `kisi_bul` ile sakini bul. Tesisin eski sakinlerini listelemek için `sakin_listesi` aracında eski sakinleri dahil et. Birden çok aday varsa seçtir.
2. Yalnız değişecek alanları iste. Ad, rol ve pay bu araçla değişmez.
3. Çıkış hesabı istenirse önce `sakin_borcu` ve `emanet_mahsup_onizlemesi` ile açık borcu ve emanet adaylarını göster.
4. `sakin_guncelle_hazirla` ile önizleme hazırla, eski ve yeni değeri yan yana göster.
5. Çıkış tarihi bugün ya da geçmişteyse kişi taşınmış sayılır. Açık borcu varsa önizleme uyarır; borç kişide kalır. Kullanıcıya söyle.
6. Açık onaydan sonra güncel kaydı `sakin_karti` ile doğrula.

## İlgili kişi, araç ve ek kullanıcı

Sakinin acil durumda aranacak yakını, aracı ve Online İşlemler ek kullanıcısı ayrı alt kayıtlardır; sakin kaydını değiştirmez.

1. Önce `sakin_alt_kayitlari` ile kişinin mevcut ilgili kişi, araç ve ek kullanıcı kayıtlarını ve kayıt kimliklerini oku. Alanlar maskeli gelir; maskeyi açmaya çalışma. Kayıt çoksa sayfa sayfa ilerle.
2. Yeni kayıt ya da dar düzenleme için ilgili aracı kullan; düzenlemede mevcut kaydın kimliğini ver, yalnız değişen alanı iste:
   - `sakin_ilgili_kisi_hazirla`: ad, yakınlık, telefon, acil durum işareti.
   - `sakin_plaka_hazirla`: plaka, marka, model, renk, otopark. Yalnız Türk plakası kabul edilir; yazımı kullanıcıya teyit ettir.
   - `sakin_oim_ek_kullanici_guncelle_hazirla`: yalnız mevcut ek kullanıcının adı ve yakınlığı. Erişim düzeyi, kimlik, abonelik, telefon ve SMS bu araçla değişmez; istenirse panelden yapılacağını söyle. Yeni ek kullanıcı eklenmez.
3. Önizlemede önceki ve yeni değeri yan yana göster; onaydan sonra `sakin_alt_kayitlari` ile kaydı geri oku.
4. Kullanıcıdan kimlik numarası ya da gereksiz kişisel veri isteme; örnekleri isimsiz ver ("ilgili kişi", "araç").
5. Ek kullanıcı kısmı yalnız Yönetim yetkisi yüksek personele açıktır. Araç yetki yoksa reddederse yetki vermeye ya da başka yoldan aşmaya çalışma; yetkili personele yönlendir.

## Mesken payları

Birden çok malik ya da kiracı olan meskende paylar rol bazında tutulur. Bu bir malik devri değildir; kişileri değiştirmez, yalnız paylaşımı düzenler.

1. `mesken_paylari` ile meskendeki etkin malik ve kiracı gruplarını, kişi kayıt kimliklerini, payları ve paydayı oku.
2. Kullanıcıdan hangi rolün (kat maliki ya da kiracı) payının değişeceğini ve her kişinin yeni payını (tam sayı) al. **Seçilen rolün bütün etkin kişileri** listede olmalıdır; eksik kişi varsa araç reddeder. Payı tahmin etme.
3. `mesken_paylari_guncelle_hazirla` ile önizleme hazırla. Önceki ve yeni payları, yeni paydayı göster. Mevcut tahakkuk ve tahsilatlar olduğu gibi kalır; yeni paylar sonraki borçlandırmalarda geçerlidir. Bunu kullanıcıya açıkça söyle.
4. Açık onaydan sonra `mesken_paylari` ile paylar ve payda ile geri oku.
5. Araç hata verirse (eksik kişi, geçersiz pay, çok büyük rol grubu, kayıt arada değişmiş) hatayı aşmak için değer uydurma; yeniden oku ya da işlemi panelden yapmayı öner.

## Dikkat

- Sakin kaydı silinmez; taşınan kişi çıkış tarihiyle kapatılır.
- Önizleme adları maskeli gösterebilir. Onay özeti neyse onu göster; maskeyi açmaya çalışma.
- Alt kayıt ve pay araçları kişiyi silmez, rol ya da erişim düzeyini yükseltmez, kimseyle iletişim kurmaz ve ödeme almaz.
- Araç "tarih çakışıyor" derse tarihi kullanıcıyla yeniden netleştir; çakışmayı aşmak için başka tarih uydurma.

Blok ve mesken kartı veya bekleyen başvuru üzerinde çalışırken [tesis-kurulumu.md](tesis-kurulumu.md) akışını izle. Sakin değişikliğinden bağımsız bir mesaj istenirse [sakin-iletisimi-ve-duyuru.md](sakin-iletisimi-ve-duyuru.md) akışında ayrı önizleme hazırla.
