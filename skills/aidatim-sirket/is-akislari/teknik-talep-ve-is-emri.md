# Teknik talep ve iş emri

Bir arıza talebini işe çevirirken, iş emrini planlarken veya durumunu incelerken.

## Talebi al ve planla

1. `ariza_talepleri` ile tesis, kategori ve dönemi süz. Yanıtsız talepler için `pending` ve gerekiyorsa yaş filtresini kullan.
2. `ariza_talebi_detayi` ile meskeni, karar durumunu ve bağlı işi doğrula. Talep kimliği ve iş kimliğini ayrı tut.
3. `is_emri_atama_adaylari` ile teknisyen ve firmayı seç. `teknik_takvim` aracının uygunluk görünümüyle çakışmaları incele.
4. Bekleyen talep için `talebi_ise_donustur_hazirla`, bağımsız iş için `is_emri_hazirla` kullan. Önizlemede tesis, mesken, atama ve planı göster.
5. Açık onaydan sonra `is_emri_detayi` ile işi doğrula. Talep dönüşümünde talebin ayrıntısında bağlı işi de kontrol et.

## İşi ilerlet

1. `is_emri_listesi` ve `is_emri_detayi` ile durumu al. `completed` onay bekleyen, `overdue` geciken işleri gösterir.
2. Atamayı değiştirmek için `is_atama_hazirla` aracında kalacak kişileri de yeni listeye ekle. Önceki ve yeni kadroyu göster.
3. Durum için `is_durumu_hazirla`, saha notu için `is_notu_hazirla` kullan. Önizlemedeki dış etkiyi belirt. Tamamlama açıklaması sakine, iş notu saha ekibine görünebilir.
4. Her değişikliği ayrı açık onay ve son kayıt denetimiyle bitir.

## Program ve rota incelemesi

1. Tesis ve gün veya dönemini doğrula. `teknik_binalar` ile Teknik Servis kapsamındaki tesisi seç. Ardından `teknik_takvim` ile ilgili planı oku.
2. Rota veya kontrol günü sorulursa `teknik_rotalar` ile ilgili kayıtları ve sayfaları incele. Dönem iş yükü için `teknik_is_yuku_raporu` kullan. Rota kaydından tek başına iş emrinin tamamlandığı sonucunu çıkarma. İlgili emir varsa `is_emri_detayi` ile durumunu doğrula.
3. Rota silme, dosya içeriği ve kontrol listesi düzenleme panel işlemleridir. Rota ve tekrarlı iş planı ekleme ya da düzenleme aşağıdaki araçlarla yapılır.

## Rota ve tekrarlı iş planı

Teknik Servis erişimi olan operatör gerekir: okuma `teknik:oku`, yazma `teknik:yaz`. Yalnız erişilebilir tesislerde çalışılır.

1. Önce keşfet: `teknik_binalar` ile tesisi, `teknik_rotalar` ve `teknik_takvim` ile mevcut rota ve planı, `is_emri_atama_adaylari` ile teknisyen ve firmayı bul. Düzenleme öncesi `teknik_plan_tanimi` ile rota ya da tekrar kaydının maskeli ayrıntısını (`rota_id` ya da `tekrar_id`) oku.
2. **Rota ekleme**: `teknik_rota_olustur_hazirla` için ad, hafta günleri, teknisyenler ve sıralı duraklar (her durak için tesis, isteğe bağlı not) gerekir. Durak sırası ziyaret sırasıdır; sırayı kullanıcıya teyit ettir.
3. **Rota düzenleme**: `teknik_rota_guncelle_hazirla` ile `rota_id` ve yalnız değişen alanlar. `etkin=false` rotayı duraklatır, `etkin=true` sürdürür; silme yoktur.
4. **Tekrarlı iş**: `teknik_tekrar_olustur_hazirla` için tesis, kategori, başlık, başlangıç ve tekrar kuralı gerekir. Bitiş, saat, açıklama, konum, mesken, öncelik, tahmini süre, teknisyen, firma ve kontrol listesi isteğe bağlıdır. Kuralı ve tarihleri kullanıcıdan al, tahmin etme. Değişiklik için `teknik_tekrar_guncelle_hazirla`, duraklatma ve sürdürme için `teknik_tekrar_durumu_hazirla` (`duraklatildi`) kullan; tekrar silinmez.
5. Önizlemede önceki ve yeni tanımı, durakları ya da üretilecek tekrar tarihlerini ve **mevcut iş emirlerine etkisini** göster. Hazır işler olduğu gibi kalır mı, yeni plan yalnız ileri tarihleri mi etkiler, bunu önizlemeden aktar.
6. Açık onaydan sonra kaydı `teknik_plan_tanimi`, `teknik_rotalar` ve `teknik_takvim` ile geri oku; kayıt kimliği ve etkin/duraklatılmış durumunu bildir. Değişiklik sırasında kayıt başkası tarafından güncellenmişse araç durur; yeniden oku ve yeniden hazırla.
7. Bu işlemler bildirim göndermez. Teknisyene ya da sakine haber gerekiyorsa kullanıcıya panelden veya ayrı iletişim akışından yapılacağını söyle.
