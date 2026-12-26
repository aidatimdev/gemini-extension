# Fatura işleme

Kullanıcı bir tedarikçi faturasını (görsel, PDF ya da yazıyla) verip Aidatım'a işlenmesini istediğinde.

## Önce anlamı netleştir

"Faturayı işle", "faturayı apartmana borçlandır" iki ayrı iş olabilir:

- **Gider kaydı (masraf):** Fatura tesisin gideri ve tedarikçiye borcu olarak kaydedilir.
- **Dairelere dağıtım (borçlandırma):** Tutar, tesisin meskenlerine borç olarak yazılır.

Kullanıcı hangisini istediğini açıkça söylemediyse sor: yalnız gider kaydı mı, dairelere dağıtım mı, ikisi de mi. İkisi de isteniyorsa iki ayrı işlemdir; her biri ayrı önizlenir ve ayrı onaylanır.

## Gider kaydı

1. Faturadan şunları oku: tedarikçi unvanı, tutar (KDV dahil toplam), fatura numarası, fatura tarihi, vade. Okuyamadığın alanı sor; tahmin etme. Belge sohbette kalır, Aidatım'a yüklenmez.
2. Tesis belli değilse sor; `tesis_listesi` ile doğrula.
3. `cari_bul` ile tedarikçiyi ara.
   - Birden çok aday dönerse kullanıcıya seçtir.
   - Kart yoksa kullanıcıya söyle. İsterse önce `cari_hazirla` ile kart açılır (bu da ayrı bir önizleme ve onaydır).
4. `kategori_listesi` ile gider kategorisini bul. Faturadan kategori çıkarıyorsan önerini söyle ve onaylat.
5. `masraf_hazirla` ile önizleme hazırla.
6. Özeti ve uyarıları göster. **Olası tekrar** uyarısı varsa (aynı fatura numarası ya da aynı tutar ve vadeyle kayıt) özellikle belirt ve kullanıcıya devam edip etmeyeceğini sor.
7. Açık onaydan sonra onay aracını çağır; sonucu ve masrafın panel bağlantısını paylaş.

Masraf ödenmemiş olarak açılır. Tedarikçiye ödeme kaydı bu akışın parçası değildir.

## Dairelere dağıtım

1. `baglanti_bilgisi` çıktısında `islem.toplu` kapalıysa ya da `borclandirma_hazirla` listende yoksa dağıtımın Aidatım panelinden yapılacağını söyle.
2. Kullanıcıya sor:
   - **Tutarın anlamı:** toplam eşit mi bölünecek, metrekareye göre mi bölünecek, yoksa mesken başına sabit tutar mı?
   - **Son ödeme tarihi** ve (farklıysa) borç tarihi.
   - **Kategori** ve borcun sakinin ekstresinde görünecek **açıklaması**.
   - Yalnız belirli daireler borçlanacaksa hangileri.
3. `borclandirma_hazirla` ile önizleme hazırla. Meskene düşen tutarı Aidatım hesaplar; kendin bölme.
4. Önizlemeden şunları göster: borçlanan mesken sayısı, toplam, gecikme zammı oranı ve kaynağı, borçlanmayan mesken sayısı, ilk satırlar, uyarılar.
5. Açık onaydan sonra onay aracını çağır.

Borçlandırma SMS göndermez. Taksitli (tekrarlı) ve sayaç okumasına dayalı borçlandırma panelden yapılır.

## Sık hatalar

- KDV hariç tutarı toplam sanmak: faturadaki genel toplamı kullan, emin değilsen sor.
- Fatura tarihi ile vadeyi karıştırmak: ikisi ayrı alandır.
- Önizlemeyi göstermeden onay aracını çağırmak: kayıt oluşturan hiçbir iş kullanıcının açık onayı olmadan tamamlanmaz.
