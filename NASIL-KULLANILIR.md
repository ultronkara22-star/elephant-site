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

## Yeni eklenenler (7 Aralık)

- **Mağazalar**: ayarlar.json içindeki `magazalar` listesi. Her mağazanın adı, adresi ve Yandex Haritalar linki ayrı yazılır.
- **sms_telefon**: SMS ile sipariş alacak cep numarası. Sabit hatta (+7 499…) SMS gitmez; boşsa SMS düğmesi görünmez.
- **Hakkımızda** metni: `hakkimizda_ru` / `hakkimizda_tr`. **Yorumlar**: `yandex_yorum_linki` (Yandex Haritalar'daki mağaza kartı).
- **Ürün detayı**: ürüne tıklayınca büyük fotoğraf, ölçü, malzeme, stok ve teslim bilgisi açılır. Ölçü ve malzeme yönetim sayfasından girilir. Her ürünün kendi linki var (…/#urun-30053).
- **Son X adet**: stok `az_stok_limiti` (varsayılan 3) ve altına inince otomatik yazar. Stok boşsa hiçbir şey yazmaz.
- **Birlikte alınanlar**: sepette ve ürün detayında aynı kategoriden öneriler. Bir ürüne özel öneri için ürüne `birlikte` alanı eklenebilir (ör. "30053, 30054").
- **Sıralama**: varsayılan, ucuzdan pahalıya, pahalıdan ucuza, ada göre.
- **Yasal sayfalar**: politika.html (gizlilik, 152-FZ) ve vozvrat.html (iade ve değişim). Şirket bilgileri ayarlar.json'dan otomatik gelir. Yayından önce bir hukukçuya okutun.
- **Yandex Metrica**: sayaç numarasını `yandex_metrika_id` alanına yazın, ölçüm başlar.
- **SEO**: Rusça sayfa başlığı ve açıklaması, robots.txt, sitemap.xml. Site Rus hosting'e taşınınca sitemap.xml ve robots.txt içindeki adres değiştirilmeli.
