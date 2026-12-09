
<p align="center">
  <img src="icon-192.png" width="112" alt="İstiğfar uygulaması ikonu">
</p><h1 align="center">50.000 İstiğfar</h1>
<p align="center">Kişisel istiğfar takip uygulaması · PWA · iOS ve Android</p>
<p align="center"><em>Her istiğfar yeni bir başlangıç.</em></p>
<p align="center"><a href="https://quitehangar.github.io/hangar1/">Uygulamayı aç</a></p>Proje hakkında
50.000 İstiğfar, günlük istiğfar adetlerini düzenli olarak kaydetmek ve kişisel 50.000 istiğfar hedefine doğru ilerlemeyi takip etmek için geliştirilmiş, Türkçe ve mobil uyumlu bir web uygulamasıdır.

Progressive Web App (PWA) yapısı sayesinde iPhone ve Android cihazlarda ana ekrana eklenebilir. Üyelik, uygulama mağazası, ayrı bir sunucu veya veri tabanı gerektirmez. İlk çevrimiçi kurulum tamamlandıktan sonra internet bağlantısı olmadan da kullanılabilir.
Özellikler
- 50.000 istiğfar hedefi, toplam çekilen ve kalan adet
- Yüzdelik ilerleme çubuğu ve bugünün toplamı
- Tarih bazlı kayıt girişi ve günlük geçmiş
- +100, +500 ve +1.000 hızlı giriş butonları
- Aynı gün içerisinde birden fazla kayıt ekleme
- Günlük toplamları düzenleme ve silme
- Cihaz üzerinde otomatik veri kaydı
- JSON formatında yedekleme ve geri yükleme
- Tam ekran uygulama deneyimi ve çevrimdışı kullanım desteği
Nasıl kullanılır?
1. Uygulamayı açın veya aşağıdaki adımlarla kendi kopyanızı yayınlayın.
2. Yeni kayıt ekle alanında tarihi seçin ve çektiğiniz istiğfar adedini girin.
3. Kaydet butonuna basın. Toplam, kalan miktar ve ilerleme oranı otomatik güncellenir.
4. Aynı tarihte yeni bir kayıt eklerseniz adet o günün mevcut toplamına eklenir. Hızlı giriş butonları yalnızca giriş alanındaki sayıyı artırır; kayıt için Kaydet butonuna basmak gerekir.
5. Geçmiş bölümünden günlük kayıtlarınızı görüntüleyebilir, düzenleyebilir veya silebilirsiniz. Düzenleme işlemi ilgili günün toplamını değiştirir.
Örneğin bir günde 1.000, ertesi gün 1.500 istiğfar kaydederseniz toplam 2.500, kalan 47.500 ve tamamlanma oranı %5 olarak gösterilir.
Telefona uygulama olarak yükleme
iPhone / iPad (Safari)
1. Uygulama adresini Safari'de açın.
2. Paylaş menüsünden Ana Ekrana Ekle seçeneğine basın.
3. Varsa Web Uygulaması Olarak Aç seçeneğini etkinleştirin.
4. Ekle butonuyla işlemi tamamlayın.
Android (Google Chrome)
1. Uygulama adresini Chrome'da açın.
2. Sağ üstteki üç nokta menüsüne basın.
3. Ana ekrana ekle veya Uygulamayı yükle seçeneğini seçin.
4. Varsa Yükle seçeneğiyle işlemi onaylayın.
Menü adları işletim sistemi ve tarayıcı sürümüne göre değişebilir. Ana ekrandaki ikondan uygulamayı internet bağlantısıyla açın ve alt kısımda Çevrimdışı kullanım hazır. mesajını kontrol edin. Daha sonra uçak modunda tekrar açarak çevrimdışı çalışmayı doğrulayın.
İlk kayıtlarınızı ana ekrana ekleme işlemi tamamlandıktan sonra girmeniz önerilir. Özellikle iOS'ta Safari ve ana ekran web uygulaması farklı depolama alanları kullanabilir.

Kendi GitHub Pages adresinizde yayınlama
Mevcut bağlantıyı kullanmak için kendi GitHub hesabınızın olması gerekmez. Kendi bağımsız uygulama kopyanızı yayınlamak isterseniz aşağıdaki adımları izleyebilirsiniz.
1. Projeyi hesabınıza kopyalayın
1. Proje deposunu açın ve GitHub hesabınıza giriş yapın.
2. Sağ üstteki Fork butonuna basın.
3. Owner alanında kendi hesabınızı seçin; depo adını örneğin istigfar yapın.
4. Create fork butonuna basın.
GitHub Free ile Pages kullanmak için deponun herkese açık (Public) olması gerekir.
2. GitHub Pages'i etkinleştirin
Kendi oluşturduğunuz fork içerisinde Settings → Pages bölümüne girin ve şu ayarları yapın:
Ayar	Değer
Source	Deploy from a branch
Branch	main
Folder	/ (root)
Enforce HTTPS	Etkin (seçenek kullanılabilir olduğunda)


Save butonuna basın. Yayınlama tamamlandığında Pages ekranında sitenizin bağlantısı görünecektir. Örneğin:
https://kullaniciadiniz.github.io/istigfar/
Depo adınız farklıysa URL'nin son bölümü de farklı olacaktır. Yayın durumunu Actions sekmesinden kontrol edebilirsiniz. Bu bağlantıyı telefonunuzun tarayıcısından açıp ana ekrana ekleyin.

Alternatif olarak GitHub'da Code → Download ZIP ile proje dosyalarını indirebilir, yeni bir depoya kök dizinde olacak şekilde yükleyebilir ve aynı Pages ayarlarını uygulayabilirsiniz.

Resmî kaynak: GitHub Pages yayın kaynağını yapılandırma.
Veri saklama ve gizlilik
Uygulama kişisel kayıtları tarayıcının localStorage alanında saklar. Kayıtlar GitHub'a veya başka bir sunucuya gönderilmez; uygulamada analitik, reklam veya merkezi kullanıcı hesabı bulunmaz.
- Uygulamayı veya telefonu kapatıp açmak normal şartlarda kayıtları silmez.
- Aynı bağlantıyı kullanan farklı cihazların kayıtları bağımsızdır; birbirine eklenmez.
- Cihazlar arasında otomatik eşitleme yapılmaz. Farklı tarayıcılar veya tarayıcı profilleri ayrı kayıt tutabilir.
- Tarayıcı/site verileri temizlendiğinde, uygulama kaldırıldığında veya cihaz değiştirildiğinde kayıtlar kaybolabilir. Tarayıcı depolama politikaları da veri kalıcılığını etkileyebilir.
- localStorage site kökenine (protokol, alan adı ve port) bağlıdır. Aynı github.io alt alanında birden fazla proje kopyası aynı depolama anahtarını kullanırsa kayıtlar ortak olabilir. Farklı hesapların github.io alt alanları birbirinden ayrıdır.
Yedekleme: Uygulamanın Kayıtları koru bölümündeki JSON yedeği al butonuyla dosyanızı güvenli bir konuma kaydedin. Yedeği geri yükle ile aynı veya başka bir cihazda kayıtlarınızı aktarabilirsiniz. Geri yükleme mevcut kayıtların yerini alır; iki kayıt kümesini birleştirmez.
Kişisel JSON yedeklerinizi veya kişisel kayıt içeren dosyaları herkese açık GitHub deponuza yüklemeyin. Uygulamanın kodu herkese açıktır; kişisel kayıtlarınız değildir. noindex etiketi erişim engeli veya parola koruması sağlamaz.

Teknik yapı
HTML, CSS ve vanilla JavaScript ile geliştirilmiştir. Ek kütüphane, paket kurulumu veya derleme işlemi gerekmez.
Dosya	Açıklama
index.html	Arayüz, sayaç, kayıt yönetimi ve yedekleme mantığı
manifest.json	PWA adı, başlangıç adresi, görünüm ve ikon tanımları
sw.js	Service Worker; çevrimdışı kullanım için uygulama dosyalarını önbelleğe alır
apple-touch-icon.png	iOS ana ekran ikonu
icon-192.png	PWA ikonu (192 × 192)
icon-512.png	PWA ikonu (512 × 512)
README.md	Proje açıklaması ve kullanım kılavuzu


Çevrimdışı destek için HTTPS ve Service Worker destekleyen bir tarayıcı gerekir. Uygulama dosyaları önbelleğe alınırken kişisel kayıtlar ayrı olarak localStorage içinde tutulur.
Geliştirme ve güncelleme
- Hedef miktar index.html içindeki TARGET sabitiyle belirlenir (varsayılan: 50000). Arayüzdeki sabit hedef metinleri de buna uygun güncellenmelidir.
- Yeni sürüm yayınlarken sw.js dosyasındaki CACHE sürümünü artırın (ör. v1 → v2). Böylece Service Worker yeni dosyaları önbelleğe alabilir.
- Mevcut kayıtlarla uyumluluk için depolama anahtarını (istigfar-50000-v1) ve JSON veri yapısını koruyun; değişiklik gerekiyorsa veri taşıma mekanizması ekleyin.
Katkı ve geri bildirim
Hata bildirimleri ve geliştirme önerileri için Issues bölümünü kullanabilirsiniz. Geri bildirimlerde kişisel istiğfar kayıtlarınızı veya yedek dosyalarınızı paylaşmayın.
Bu projenin amacı, düzenli istiğfar alışkanlığını kolaylaştıran sade ve kişisel bir takip aracı sunmaktır. 50.000 sayısı uygulamanın takip hedefidir.

Allah kabul etsin.
