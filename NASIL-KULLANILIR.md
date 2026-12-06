# Elephant sitesi: nasıl kullanılır

Site 3 dosyadan oluşur ve hepsi bu klasörde:

- **index.html**: vitrin, sepet, sipariş formu. Değiştirmeniz gerekmez.
- **ayarlar.json**: mağaza adı, adres, telefon, VK/Telegram/MAX/WhatsApp, yasal bilgi, teslimat ücreti ve özellik anahtarları. Not Defteri ile açın; bir özelliği kapatmak için `true` yerine `false` yazın. Boş bırakılan iletişim kanalı sitede görünmez.
- **urunler.json**: ürün listesi (şu an DDSTYLE sitesinden alınmış 462 ürün; fiyatlar boş olduğu için sitede "Цена по запросу" yazıyor, fiyat girildikçe görünür) (kod, ad, kategori, fiyat, indirimli_fiyat, stok, birim, aciklama, resim, aktif). Ürünler yönetim sayfasından ya da Excel/CSV aktarımıyla eklenir.

## Rusya için yapılanlar

- Varsayılan dil Rusça, sağ üstten Türkçeye geçilir (babanız için). Fiyatlar ruble.
- Google Fonts gibi Rusya'da yavaş ya da engelli olabilen dış servis yok; site hiçbir dış sunucuya bağlanmaz.
- WhatsApp ve Telegram Şubat 2026'dan beri Rusya'da engelli. Bu yüzden sipariş şöyle gider: müşteri formu doldurur, sipariş metni hazırlanır, müşteri SMS, VK, Telegram, MAX ya da (açıksa) WhatsApp ile gönderir veya arar. Hangi kanalların görüneceği ayarlar.json'dan seçilir.
- Harita bağlantısı Yandex Haritalar.
- Formda kişisel veri onay kutusu var (152-FZ). Altbilgide ИП/ИНН/ОГРНИП satırı var; uzaktan satışta satıcı bilgisinin gösterilmesi gerekiyor.

## Gerçek yayın (önemli)

Şu anki bağlantı claude.ai üzerinde, yalnızca demo içindir. claude.ai Rusya'dan açılmaz. Gerçek site için bu klasördeki dosyaları Rusya'da çalışan herhangi bir statik barındırmaya yükleyin, örneğin Beget, Timeweb, REG.RU hosting ya da Yandex Cloud Object Storage (statik site). Alan adını (.ru) REG.RU veya RU-CENTER'dan alabilirsiniz. Veritabanı ya da sunucu programı gerekmez; dosyaları yüklemek yeterli.

Siparişler sitede saklanmadığı için Rusya'daki veri yerelleştirme kuralı açısından risk düşük, ama gizlilik politikası sayfası ve yasal bilgiler için yayın öncesi bir muhasebeci/hukukçuya danışın.
