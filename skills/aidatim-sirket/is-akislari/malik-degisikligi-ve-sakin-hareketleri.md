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

1. `kisi_bul` ile sakini bul; birden çok aday varsa seçtir.
2. Yalnız değişecek alanları iste. Ad, rol ve pay bu araçla değişmez.
3. `sakin_guncelle_hazirla` ile önizleme hazırla; eski ve yeni değeri yan yana göster.
4. Çıkış tarihi bugün ya da geçmişteyse kişi taşınmış sayılır. Açık borcu varsa önizleme uyarır; borç kişide kalır. Kullanıcıya söyle.
5. Açık onaydan sonra onay aracını çağır.

## Dikkat

- Sakin kaydı silinmez; taşınan kişi çıkış tarihiyle kapatılır.
- Önizleme adları maskeli gösterebilir. Onay özeti neyse onu göster; maskeyi açmaya çalışma.
- Araç "tarih çakışıyor" derse tarihi kullanıcıyla yeniden netleştir; çakışmayı aşmak için başka tarih uydurma.
