 * Alanadı siparişleri 12 aylık periyotlar ile ekleniyor.
 * Alanadı uzantısı için sistemde bir kayıt bulunuyor. domain_extensions tablosunda. Her bir uzantı ise serviceID üzerinden bir service bağlı.
 * Alanadı siparişi bir müşteri ile ilişkilendirilir.
 * Alanadı sipariş id bilgisi rasgele henüz kullanılmamış bir id kullanır.
 * İlgili servis detayları yüklenir, servise ait bazı bilgilerin kullanılması gerekebilir (net değil)
 * Servislerde kurulum ücreti ve kurulum ücret indirimi bulunmakta. setup ve setup_discount alanları ile yönetiliyor. kurulum maliyeti setup - setup_discount şeklinde hesaplanır.
 * Alanadı ücreti için domain_extensions tablosundaki priceRenew alanı kullanılır.
 * Ödeme tipi olarak da recurring tercih edilir, yani tekrarlı ödeme, örneğin yıllık alanadı kaydı yapıldığında ödeme yıllık döngüde tekrar eder.
 * Sipariş için başlangıç zamanı yani dateStart bilgisi girilmişse bu bilgi dikkate alınır yoksa bugünün tarihi dikkate alınır. CURDATE() kullanılmış ama bunu veritabanı bağımsız hale getirmek iyi olur. dateStart belirtilmişse onda sorun yok.
 * Müşteri grupları için (client_groups) discount_rate, yani indirim oranı tanımlanmışsa ona göre indirim uygulanacak. discount_rate bilgisi 0 ile 1 arasında ise priceRenew ile alınan alanadı ücret bilgisi `$price = $price * (1 - $client_discount)` formülü ile tekrar hesaplanır. Aynı zamanda kurulum ücreti de client_discount bilgisinden nasibini alır. O da `$setup = $setup * (1 - $client_discount)` şeklinde tekrar hesaplanır.
 * orders tablosuna kayıt eklenir.
 * Ödeme tipi `free` ya da `onetime` ise  siparişe ait dateEnd bilgisi hesaplanır. Hesaplama sırasında dateStart bilgisi kullanılır.