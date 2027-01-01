# Sayaç borçlandırması

Son endekslerden meskenlere tüketim borcu hazırlanırken.

1. Tesisi, kategori ve borç dönemini `tesis_listesi` ile `kategori_listesi` üzerinden doğrula. `baglanti_bilgisi` ile toplu işlem iznini kontrol et.
2. `tesis_sayac_okumalari` ile önceki dönemi ve mesken endekslerini aç. `tahakkuk_listesi` ile aynı dönem ve kategoride ödenmiş satırları da içeren tekrar kontrolü yap.
3. Mesken reflerini ve son endeksleri doğrula. Fatura toplamı veya birim fiyattan birini, varsa ortak alan yüzdesi ve dağıtımını, borç tarihini, vadeyi ve açıklamayı al. Eksik, çakışan veya geriye giden endeksi kullanıcıyla netleştir.
4. `sayac_borclandirma_hazirla` ile tesis, kategori ve son endeksleri önizle. Tüketimi, ortak alan ve sakin paylarını, mesken borçlarını, toplamı ve uyarıları Core çıktısından göster.
5. Açık onaydan sonra `sayac_aski_listesi` ile dönem ve kayıtlı endeksleri denetle. Dönem refini kullanarak satırları oku. Değişen endeks veya dönem için yeniden önizleme ve onay al.

Sayaç borçlandırması SMS göndermez. Emanet mahsubunu araç veya panel sonucundan doğrula.
