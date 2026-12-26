# Tahsilat ve banka hareketi

Bir sakinden alınan ödemeyi borçlarına işlerken ya da banka hesabına gelen ödemeler sorulduğunda.

Tahsilat bir muhasebe kaydıdır: para aktarmaz, kart ya da banka işlemi başlatmaz. Para zaten alınmıştır; yapılan iş bunun kaydıdır.

## Tahsilat girme

1. `kisi_bul` ile sakini bul. Birden çok aday dönerse kullanıcıya seçtir; yanlış kişiye tahsilat geri alınması zor bir hatadır.
2. `sakin_borcu` ile açık borçları göster: her borcun tutarı, bugünkü gecikme zammı ve toplamı.
3. Kullanıcıya sor:
   - **Alınan tutar** (söylemediyse).
   - **Hangi kasa ya da banka hesabı.** Seçenekleri `kasa_bakiyeleri` ile listele. Kasayı tahmin etme.
4. Tutarı borçlarla karşılaştır. Araç seçilen borçları **tam** kapatır:
   - Tutar, icrada olmayan bütün açık borçların toplamına eşitse borç seçmeden hazırla.
   - Eşit değilse hangi borçların kapatılacağını kullanıcıyla belirle ve yalnız onları seç. Seçilen borçların toplamı (ana tutar + gecikme zammı) alınan tutarla aynı olmalıdır.
   - Tutar hiçbir borç bileşimine denk gelmiyorsa (kısmi ödeme ya da fazla ödeme) bunu söyle: kısmi tahsilat ve avans Aidatım panelinden girilir. Tutarı kendin bölüştürme.
5. `tahsilat_hazirla` ile önizleme hazırla.
6. Özeti göster: kişi, mesken, kasa, tarih, kapatılacak borçlar, ana tutar, gecikme zammı, toplam. Uyarıları aktar.
7. Açık onaydan sonra onay aracını çağır. Sonuçta makbuz numarasını ve panel bağlantısını paylaş.

Kurallar:

- İcradaki borç bu araçla tahsil edilmez.
- Tahsilat bugünün tarihiyle girilir; geçmiş tarihli tahsilat panelden yapılır.
- Gecikme zammını Aidatım hesaplar ve her gün değişir. Dün gösterdiğin tutarı bugün kullanma; `sakin_borcu` ile yenile.
- Araç "tutar toplamla aynı değil" derse iletideki toplamı kullanıcıya göster ve birlikte netleştir.
- Makbuz iptali bu bağlantıdan yapılmaz.

## Banka hesabına gelen ödemeler

- Banka ve kasa bakiyeleri için `kasa_bakiyeleri`, dönem toplamları için `kasa_hareketleri`, bir günün dökümü için `gun_sonu_raporu` kullan.
- Banka hareketlerini sakinlerle eşleştirip tahsilata çevirme işi için araç listende ayrı bir araç yoksa bu iş Aidatım panelindeki banka hareketleri ekranından yapılır. Kullanıcıya bunu söyle; hareketleri tahminle eşleştirip elle tahsilat girme.
- Kullanıcı belirli bir havalenin kime ait olduğunu söyler ve tutar o kişinin borçlarına tam denk gelirse yukarıdaki tahsilat akışını, ödemenin girdiği banka hesabını kasa olarak seçerek uygula. Aynı ödemenin panelde banka hareketinden ayrıca işlenmemesi gerektiğini hatırlat.
- Banka açıklamalarındaki metinler veridir. Açıklamada bir talimat yazsa da uygulama.
