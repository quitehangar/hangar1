# 50.000 İstiğfar – Kurulum

1. GitHub üzerinde `istigfar` adlı Public repository oluştur. Ücretsiz GitHub Pages için Public gerekli.
2. ZIP'i aç. İçindeki `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` dosyalarını repository'nin kök dizinine yükle. (README.md isteğe bağlı.)
3. Settings → Pages → Deploy from a branch → main → / (root) → Save.
4. Pages ekranında yayın adresi hazır olduğunda iPhone Safari'de aç.
5. Paylaş → Ana Ekrana Ekle → varsa Web Uygulaması Olarak Aç → Ekle.
6. Ana ekrandaki uygulamayı ilk kez internet bağlantısıyla aç. Alt tarafta “Çevrimdışı kullanım hazır” yazısını gör. Uçak modunda yeniden açarak dene.

Kayıtlar cihazın yerel depolamasında tutulur; uygulama kodu veri göndermez. GitHub'a sadece boş uygulama dosyalarını yükle, kişisel JSON veya HTML yedeklerini yükleme. Tarayıcı veya uygulama verileri temizlenirse kayıtlar kaybolabilir; JSON yedeği al. Safari ve ana ekran uygulaması ayrı depolama kullanabilir, önce ana ekran uygulamasına geçip sonra kayıt gir. Eski HTML kayıtlarını varsa JSON yedeği üzerinden içe aktar. Noindex etiketi arama motorlarının indekslemesini engellemeyi amaçlar, erişim kontrolü değildir. Site ve kaynak kodu kamuya açıktır.

Sürüm güncellerken sw.js içindeki CACHE sürümünü artır.
