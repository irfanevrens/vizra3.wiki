 * domains tablosuna yeni kayıt eklenir, hangi alanadı için sipariş ekleniyorsa ona göre yeni kayıt eklenir. id bilgisi olarak daha önce domains tablosunda kullanılmamış bir id bilgisi tercih edilir. moduleID bilgisi için domain_extensions üzerindeki alanadı uzantısına göre bulunacak kaydın detayındaki bilgi kullanılır. İlerleyen adımlar ile sipariş eklendikten sonra tekrar domains tablosuna kaydedilen kayıt ile de ilişkilendirilir.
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
 * free ve addon olmayan siparişler için bir işlem yapılıyor, `service_price_options` tablosunda detayı olanlar için, ama bunun alanadı ile ilgisi yok gibi.
 * Alanadı kayıt işlemi için bir fatura oluşturulmak isteniyorsa, fiyat olarak `priceRegister` bilgisi ile `priceRenew` bilgisi kullanılarak bir hesaplama yapılır. Kayıt işlemi için 1 yılık ücret alınır, eğer 12 aydan daha fazla bir periyot için kayıt yapılıyorsa 1 yıldan daha fazla kayıt için `priceRenew` bilgisi dikkate alınarak işlem yapılır.
 * Kurulum ücreti varsa onun için de ayrıca `order_bills` tablosuna bir kayıt eklenir.
 * Ödeme yapıldıysa `pending-provision` ödeme yapılmadıysa `pending-payment` olarak işaretleme yapılır.
 * `domregister` isminde bir Job oluşturulur.
 * Siparişe ait periyor bilgisi de 12 olarak kaydedilir.
 * Service ait moduleCmd bilgisi boş değilse bazı işlemler yapılır, daha sonra detaylandırılacak.