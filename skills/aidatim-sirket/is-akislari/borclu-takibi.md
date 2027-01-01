# Borçlu takibi

Bir tesisin borçlu sakinlerini incelerken ve sonraki adımı belirlerken.

## Güncel liste

1. Tesis, vade aralığı, devir tercihi ve varsa alt sınırı netleştir.
2. `alacak_listesi` ile `gorunum: kisi` seç. Alt sınır için `en_az_tutar`, kategori kırılımı için `detay` kullan. Portföyün ay sonuna kadar vadeli satırları için `tesis_alacaklari` aracına geç.
3. Seçilen sakin için `sakin_borcu` ile vade, gecikme zammı ve icra durumuna bak. Geçmiş ödeme davranışı için `sakin_ekstresi`, vade dönemine göre tesis kişi ekstreleri için `tesis_kisi_ekstreleri` kullan.
4. Takip önerisini gözlenen borç ve ödeme geçmişine bağla. Kayıtlı tutarı ve verinin ait olduğu anı belirt.
5. Kullanıcı not isterse `not_hazirla` ile önizle. Açık onaydan sonra `sakin_notlari` ile sonucu doğrula.

## Kayıtlı alacak listesi

1. `kayitli_alacak_listeleri` ile listeyi seç. Refi aynı aracın `liste` girdisine ver ve güncel satırları aç.
2. Panelin kayıtlı liste kartları ve bekleyen gönderim özeti için `alacak_listeleri_ozeti` kullan. Borçlu satırları ve tutarları yalnız seçilen tesis kapsamıyla ver. İcra içeren liste için Hukuk izni gerekir.
3. `alacak_gonderim_planlari` ile gün, saat, kanal ve etkinliği oku. `alacak_gonderim_kayitlari` ile mevcut çalışmanın durumuna ve son geçerliliğine bak.
4. Kullanıcı gönderim isterse [borc-hatirlatmasi-ve-gonderim-takibi.md](borc-hatirlatmasi-ve-gonderim-takibi.md) akışında alıcıları ayrıca önizle.
