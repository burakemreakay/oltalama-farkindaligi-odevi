# Sentetik Oltalama E-posta Örnekleri Veri Seti

### Örnek #01: Banka Hesap Askıya Alma
* **Gönderen:** `Müsteri Hizmetleri <guvenlik@banka-destek1.com>`
* **Konu:** ACİL: Hesabınız 24 Saat İçinde Askıya Alınacaktır!
* **İçerik:** Sayın Müşterimiz, hesabınızda olağandışı bir giriş tespit edilmiştir. Güvenliğiniz için bilgilerinizi aşağıdaki bağlantıdan doğrulamanız gerekmektedir. Aksi halde hesabınız kalıcı olarak kapatılacaktır. `[Bilgileri Doğrula]`
* **Analiz:** Resmi banka alan adı yerine `-destek1.com` kullanılmış ve panik yaratılmıştır.

### Örnek #02: Kargo Teslimat Hatası
* **Gönderen:** `Kargo Takip <bildirim@kargo-teslimat-bilgi.net>`
* **Konu:** Paketiniz adres nedeniyle teslim edilemedi
* **İçerik:** Sayın Müşteri, KRP-88421 takip numaralı gönderiniz dağıtıma çıkarılmış ancak adres eksikliği nedeniyle şubeye geri dönmüştür. Yeniden dağıtım için 14,90 TL işlem ücretini onaylayın: `http://bit.ly/kargo-onay-2026`
* **Analiz:** Kısaltılmış URL gerçek hedefi gizlemekte ve küçük bir ücret üzerinden kart bilgisi hedeflenmektedir.

### Örnek #03: Şirket İçi BT Şifre Sıfırlama
* **Gönderen:** `BT Destek <admin@sırket-it.com>`
* **Konu:** Zorunlu Güvenlik Güncellemesi ve Şifre Değişikliği
* **İçerik:** Tüm personelin dikkatine, sunucu bakımı nedeniyle şirket e-posta şifrenizi bugün mesai bitimine kadar yenilemeniz zorunludur. Mevcut şifrenizle giriş yaparak yeni şifrenizi tanımlayın.
* **Analiz:** Alan adında Türkçe karakter (`ı` harfi) kullanılarak görsel benzerlik (Typosquatting) oluşturulmuştur.

### Örnek #04: Hediye Çeki / Çekiliş
* **Gönderen:** `Kampanya Merkezi <odul@alisveris-kazanc.org>`
* **Konu:** Tebrikler! 5.000 TL Değerinde Hediye Çeki Kazandınız
* **İçerik:** Yapılan çekiliş sonucunda telefon numaranız 5.000 TL hediye çeki kazanmıştır. Ödülünüzü tanımlamak için T.C. kimlik numaranız ve telefon bilgilerinizle formu doldurun.
* **Analiz:** Talep edilmeyen bir ödül üzerinden hassas kişisel veriler toplanmaya çalışılmaktadır.

### Örnek #05: Fatura / Ödeme Dekontu
* **Gönderen:** `Muhasebe Departmanı <fatura@tedarik-finans.com>`
* **Konu:** Gecikmiş Ödeme Bildirimi - Fatura No: #9941
* **İçerik:** Ekte yer alan faturanın ödemesi henüz hesabımıza geçmemiştir. Detayları inceleyip tarafımıza dönüş yapmanızı rica ederiz.
* **Ek Dosya:** `Fatura_9941_Detay.pdf.exe`
* **Analiz:** Zararlı yazılım içeren çalıştırılabilir dosya (`.exe`), PDF ikonu/uzantısı arkasına gizlenmiştir.