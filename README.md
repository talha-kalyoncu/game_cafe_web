# Game Cafe - İnternet Kafe Web Sitesi

**Talha Kalyoncu**  
Kocaeli Üniversitesi, Teknoloji Fakültesi  
Bilişim Sistemleri Mühendisliği Bölümü  
Öğrenci numarası: **241307096**  
TBL303 Web Tasarımı, 2026-2027 Güz Dönemi

**Proje dosyaları:** [Google Drive klasörünü aç](https://drive.google.com/drive/folders/1pVTxfPPPonjPUh3A0WNAzyQ1vYtHvTjf)  
**Yayımlanan site:** [Game Cafe web sitesini aç](https://talha-kalyoncu.github.io/game_cafe_web/)  
**GitHub kod deposu:** [game_cafe_web](https://github.com/talha-kalyoncu/game_cafe_web)

## Özet

Bu projede Game Cafe adlı örnek bir internet kafe için mobil cihazlara uyumlu bir web sitesi hazırladım. Ana siteyi FlexStart, duyuru yönetim panelini ise Volt Bootstrap şablonundan yararlanarak tasarladım. Sitede oyun alanları, saatlik ücretler, duyurular, iletişim bilgileri ve istatistikler yer alıyor. Projeyi GitHub Pages üzerinden yayımladım. Yönetim paneli ve iletişim formu, kullanım akışını sunucu bağlantısı olmadan gösterecek şekilde hazırlandı.

**Anahtar kelimeler:** İnternet kafe, duyarlı web tasarımı, Bootstrap, duyuru yönetimi, GitHub Pages.

## I. Giriş

Web Tasarımı dersi kapsamında internet kafe konusunu seçtim. Siteyi planlarken bir ziyaretçinin ilk bakacağını düşündüğüm üç bilgiye odaklandım: hangi oyun alanlarının olduğu, donanımların özellikleri ve saatlik kullanım ücreti. Projenin ilk aşamasında ders isterlerine bakarak sayfa ve özellik listesini çıkardım. Estanbul Gaming sitesini de oyun alanları, donanımlar ve ücretlerin nasıl sunulduğunu görmek için inceledim.

## II. Şablon Seçimi ve Özelleştirme

Ana site için Bootstrap tabanlı [FlexStart](https://bootstrapmade.com/flexstart-bootstrap-startup-template/) şablonunu seçtim. Şablondaki menü, duyarlı sütunlar, hareketli kapak görseli ve galeri düzeni projeye uygun bir başlangıç sağladı. Koyu arka plan ve mor vurgularla internet kafe temasını oluşturdum. Kapak, oyun alanı ve duyuru görsellerini değiştirdim. Menü başlıklarını, kartları ve alt bilgi alanını da Game Cafe içeriğine göre düzenledim.

Yönetici ekranında [Volt Bootstrap](https://themesberg.com/docs/volt-bootstrap-5-dashboard/getting-started/overview/) şablonunun panel, kart ve form düzeninden yararlandım. Dosyaları Visual Studio Code'da düzenledim. Sayfaların yapısı için HTML, renk ve yerleşim için CSS, form etkileşimleri için JavaScript kullandım.

![Şekil 1. Game Cafe ana sayfasının üst bölümü](assets/img/readme-sekil-1.jpg)

*Şekil 1. Game Cafe ana sayfasının üst bölümü.*

## III. Site Yapısı ve Oyun Alanları

Üst menüde “Oyun Alanlarımız” başlığı üç detay sayfasına açılıyor. “Bizi Tanı” menüsünden de Hakkımızda, Misyonumuz ve Vizyonumuz bölümlerine ulaşılabiliyor. Galeri ve iletişim alanlarına ana sayfadan erişilebiliyor. Ziyaretçiye açık sayfalarda aynı üst menü ve alt bilgi düzenini kullandım. Alt bilgide adres, iletişim bilgileri, sosyal medya bağlantıları ve tasarımcı bilgileri yer alıyor.

Ana sayfadaki slider, Orta Segment PC, Üst Segment PC ve PlayStation 5 Pro seçenekleri arasında beş saniyede bir ilerliyor. Oklarla elle de değiştirilebiliyor. Her görsel ve başlık ilgili oyun alanının detay sayfasına götürüyor. Detaylarda görsel, açıklama, sistem özellikleri veya konsol ekipmanları ve saatlik ücret yer alıyor.

![Şekil 2. Ana sayfadaki otomatik oyun alanı slider'ı](assets/img/readme-sekil-2.jpg)

*Şekil 2. Ana sayfadaki otomatik oyun alanı slider'ı.*

![Şekil 3. Oyun alanı detay sayfası](assets/img/readme-sekil-3.jpg)

*Şekil 3. Oyun alanı detay sayfası.*

## IV. Duyurular ve Yönetim Paneli

Ana sayfada en yeni üç duyuru gösteriliyor. “Daha Fazla” bağlantısı, beş duyurunun tamamını yeniden eskiye sıralayan ayrı bir sayfayı açıyor. Duyuru seçildiğinde görseli, tarihi ve açıklaması bir açılır pencerede (modal) gösteriliyor. Fiyat listesi duyurusuna ayrıca PDF bağlantısı ekledim.

![Şekil 4. Fiyat güncellemesi duyurusunun ayrıntı penceresi](assets/img/readme-sekil-4.jpg)

*Şekil 4. Fiyat güncellemesi duyurusunun ayrıntı penceresi.*

Yönetim panelinde duyuru başlığı, içeriği, kapak görseli ve dosya eki girilebiliyor. PDF, Word ve uygun görsel dosyaları seçilebiliyor. Form gönderildiğinde duyuru, yönetim panelindeki listeye ekleniyor ve yeni tarih otomatik veriliyor. Bu işlem açık sayfadaki gösterim için çalıştığından, herkese açık duyuru listesini güncellemek için proje dosyalarının yeniden yayımlanması gerekiyor.

![Şekil 5. Yönetim panelinde duyuru ekleme formu](assets/img/readme-sekil-5.png)

*Şekil 5. Yönetim panelinde duyuru ekleme formu.*

## V. İstatistikler ve İletişim

Ana sayfadaki halka grafik, 50 orta segment PC, 30 üst segment PC ve 12 konsolun toplam kapasite içindeki payını gösteriyor. İnternet hızı, oyun sayıları ve günlük çalışma süresi ayrı sayaçlarla veriliyor. Yönetim panelindeki sütun grafik ise 1-7 Aralık arasındaki örnek ziyaretçi sayılarını karşılaştırıyor. Bu değerler ders projesi için oluşturuldu.

![Şekil 6. Ana sayfadaki kapasite grafiği ve sayaçlar](assets/img/readme-sekil-6.png)

*Şekil 6. Ana sayfadaki kapasite grafiği ve sayaçlar.*

İletişim bölümünde proje için seçilen konumu Google Haritalar ile gösterdim. Şikâyet ve öneri formunda ad, e-posta, konu ve mesaj alanları bulunuyor. Form, bir mesajın nasıl hazırlanacağını gösteriyor ve gönderim için sunucu bağlantısı gerektiğini ekranda belirtiyor.

![Şekil 7. İletişim formu ve konum haritası](assets/img/readme-sekil-7.jpg)

*Şekil 7. İletişim formu ve konum haritası.*

## VI. Duyarlı Tasarım ve Yayınlama

Geniş ekranda yan yana duran kartlar, dar ekranlarda mevcut alana göre alt alta geçiyor. Küçük ekranlarda üst menü açılır menüye dönüşüyor. Böylece oyun alanları, ücretler ve duyurular telefon üzerinden de okunabiliyor. Projeyi GitHub deposuna aktardım ve GitHub Pages üzerinden yayımladım.

![Şekil 8. Game Cafe sitesinin telefon görünümü - ana sayfa](assets/img/readme-sekil-8a.jpg)

*Şekil 8. Game Cafe sitesinin telefon görünümü - ana sayfa.*

![Game Cafe mobil menü görünümü](assets/img/readme-sekil-8b.jpg)

*Game Cafe mobil menü görünümü.*

## VII. Karşılaştığım Sorunlar ve Çözümler

İlk yayında yerelde görünen bazı görseller çevrim içi sitede açılmadı. Depodaki klasörleri ve dosya adlarını HTML'deki yollarla karşılaştırdım. Eksik görselleri doğru klasörlere ekleyip yolları düzenleyince görseller yayında da açıldı. GitHub'ın web arayüzündeki toplu dosya yükleme sınırı nedeniyle dosyaları gruplar hâlinde yükledim.

Bir diğer sorun, duyuru kartında fazla bilgi olunca ana sayfanın kalabalık görünmesiydi. Ana sayfadaki listeyi üç kartla sınırladım. Tüm duyuruları ayrı sayfada ve ayrıntıları açılır pencerede göstererek kullanıcının istediği bilgiye ulaşmasını kolaylaştırdım.

## VIII. Sonuç

Game Cafe projesinde hazır bir şablonu internet kafe temasına uyarladım ve oyun alanları, duyurular, iletişim ve yönetim panelinden oluşan bir site hazırladım. Bu süreçte özellikle sayfalar arası bağlantıları kurmayı, küçük ekranlarda kart düzenini ayarlamayı ve yerelde çalışan dosya yollarını yayında da kontrol etmeyi öğrendim.

## Kaynakça

1. Kocaeli Üniversitesi, TBL303 Web Tasarımı Dersi Proje İsterleri PDF'i.
2. [Estanbul Esports & Gaming Center - Oyun merkezi tanıtım sitesi](https://www.estanbulgaming.com/).
3. [BootstrapMade - FlexStart Bootstrap Template](https://bootstrapmade.com/flexstart-bootstrap-startup-template/).
4. [Themesberg - Volt Bootstrap 5 Dashboard](https://themesberg.com/docs/volt-bootstrap-5-dashboard/getting-started/overview/).
5. [Talha Kalyoncu - Game Cafe yayımlanan proje sitesi](https://talha-kalyoncu.github.io/game_cafe_web/).
6. [W3Schools - HTML, CSS ve JavaScript](https://www.w3schools.com/html/).
