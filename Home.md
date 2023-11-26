# Taslak

Hoşgeldiniz. Bu döküman sistemin incelenmesi ile ortaya çıkan analiz detaylarını içermektedir.

## Tanımlar

Bu başlık altında sistemi oluşturan bileşenler ele alınır.

### Client

#### fnote

Flash not bilgisidir. Not alanı boş değilse müşteri detay sayfasının üst kısmında uyarı olarak gösterilir. Müşteriye ait dikkat çeken bir not gerektiğinde kullanılabilir.

### Service

#### expire

Sadece ücretsiz ve tekrarlı olmayan yani tek seferlik ödemeli siparişler için kullanılan bir bilgidir. Bu bilgi ile bir siparişin bitiş zamanı hesaplanır. Muhtemel değerler şu şekildedir;

* `never`
* x day
* x month
* x year

### OrderBill

#### parentID

TODO

#### orderID

Hangi siparişe ait olduğunu belirtir.

#### clientID

Hangi müşteriye ait olduğunu belirtir.

#### paymentID

TODO

#### status

* `paid` ödendi demektir.
* `unpaid` henüz ödenmedi demektir.

#### type

* `recurring` tekrarlı ödeme demektir.
* `onetime` tek seferlik ödeme demektir.

#### amount

Ödeme miktarını belirtir.

#### paycurID

Ödemenin hangi para birimi ile yapılacağını belirtir.

#### xamount

TODO

#### description

Ödeme için açıklama bilgisidir.

#### mail_count

TODO

#### dateDue

Ödemenin son tarihini belirtir. Sipariş oluştururken sipariş tarihi girildiyse girilen sipariş tarihi son ödeme tarihi olarak değerlendirilir. Eğer sipariş tarihi girilmediyse `bugün` sipariş tarihi olarak dikkate alınacağı için son ödeme tarihi de `bugün` olarak kaydedilir.

#### datePayed

Ödemenin yapıldığı tarihi belirtir.

#### dateStart

TODO

#### dateEnd

TODO

## Yeni Genel Sipariş Ekleme

Yeni bir servis siparişi alanadı siparişinden farklı bir akışa sahiptir. Genel hatları ile ortak bir çok noktası bulunsa da yine de tür bakımından farklı değerlendirip ayrı bir şekilde analizi yapılacak.

### Teknik Akış

* Siparişe ait başlangıç zaman bilgisi kullanıcı tarafından seçilir.
* Bir sipariş için bir de servis bağımlılığı vardır. Bu bağımlılık sayesinde siparişe ait bazı temel değerler öngörülebilir. Örneğin servis grubu 10 ise domain siparişi oluşacaktır gibi.
* Form submit edildiğinde servisId, clientId ve period bilgisi ile işleme devam edilir. servisId bilgisine az önce değinildi. clientId bilgisi ise siparişin hangi müşteri ile ilişkilendirileceğini belirler. period bilgisi ise ödemeye ait periyot bilgisidir. Örneğin aylık 10 TL gibi.
* Sipariş oluşturma sırasında domain siparişi olmadığı ve kupon seçilmediği varsayılır.
* orders tablosunda daha önce kullanılmamış bir orderId oluşturulur.
* Seçilen servise ait detaylar veritabanından yüklenir.
* Servis için kurulum ücret indirimi tanımlanmış ise kurulum ücretinden bu bilgi çıkartılarak kurulum ücret maliyeti belirlenir ve bir değişkene set edilir.
* Servise ait ödeme seçenekleri elde edilir. Ödeme seçenekleri elde edilirken fiyat bilgisinden indirim bilgisi çıkartılarak hesaplanan ücret bilgisi dikkate alınır. Bu fiyat bilgisi ise periyot özelinde bir bilgidir. Her bir periyot için bir fiyat bilgisi bulunabilir. Örneğin 1 aylık için ücret 100 TL ise 3 aylık için ücret 200 TL olabilir.
* Elimizdeki periyot bilgisine göre de hangi fiyatın dikkate alınacağı belirlenmiş olur. Kullanıcı ödeme seçeneklerinden birisini seçerek buraya geldiği için ilgili periyot için fiyat seçeneği elimizde demektir.
  * sipariş için parentId bilgisi varsa (şuanki senaryo için yok) ve periyot için de fiyat bilgisi bulunamadıysa ya da 0 olarak elde edildiyse
    * Servise ait ödeme seçenekleri üzerinde üzerinde dönülür ve ilk key value bilgisi elde edilerek `($key / $value) * $period` formülüne göre ücret belirlenir.
  * Ödeme seçenekleri tanımlanmamışsa
    * tekrarlı ödeme seçeneği tanımlanmamış demektir.
    * Bu yüzden `$payType` bilgisi ya `free` olacaktır ya da `onetime` olacaktır
      * Eğer servis kurulum ücreti de yoksa `free` olacaktır.
      * Kurulum ücreti varsa siparişin ücreti sadece kurulum ücreti olacaktır.
    * Ödeme seçeneklerinin olmaması periyot bilgisini 0 olması anlamına gelir.
  * Ödeme seçenekleri tanımlandıysa `$payType` bilgisi `recurring` olacaktır. Ödenmesi gereken ücret ise periyot bilgisine göre belirlenmiş olur.
* Sipariş için başlangıç zamanı seçilmiş ise;
  * başlangıç zaman bilgisi olarak bu tarih dikkate alınır.
  * `$curDate` bilgisi olarak da başlangıç zaman bilgisini kullanarak `Y-m-d` formatında tarih bilgisi elde edilir.
* başlangıç zamanı seçilmediyse
  * başlangıç zamanı olarak şuanki tarih dikkate alınır
  * `$curDate` bilgisi de aynı şekilde şuanki tarih dikkate alınarak `Y-m-d` formatında elde edilir.
* Müşterinin bulunduğu grup için bir indirim oranı tanımlandıysa ve bu oran 0'dan büyük 1'den küçük ise
  * hem `$price` bilgisine hem de `$setup` ücretine bu indirim oranı yansıtılır.
* Siparişler tablosuna eldeki bilgiler ile yeni kayıt eklenir.
* `$payType` bilgisi `free` ya da `onetime` ise siparişin bitiş tarihi belirlenir. Bitiş tarihi belirlenirken başlangıç tarih bilgisi kullanılır.
  * Servis için bitiş tarihi `never` olarak işaretlendiyse geriye 0 dönülür. Bu bitiş tarihinin olmadığı anlamına gelir.
  * Servis'e ait `expires` bilgisi gün, ay ya da yıl bazlı belirlenebiliyor. Buna göre bitiş tarihi hesaplanır ve sipariş için `dateEnd` bilgisi olarak kaydedilir.
* Bu aşamadan sonra siparişin servis ile bağlanması aşamasına geçilir.
  * Servis için bir serverId bilgisi belirlenmişse  bu bilgi siparişin `serverID` bilgisi olarak kaydedilir.
  * Servise ait özellikler elde edilir ve her bir özellik için şu işlemler yapılır;
    * Servis özellik tipi için `encrypted` bilgisi `true` ise servis özelliği `encrypt` edilir.
    * Bu bilgi sipariş özelliği olarak veritabanına eklenir. `clientCanSee` bilgisi de servis özelliğindeki bilgi ile aynı olacak şekilde eklenmiş olur.
* form'dan submit edilen `serverID` bilgisi siparişe ait `serverID` bilgisi üzerinde yazılır.
  * Sunucu seçme işlemi servis bazında ayarlanabiliyor. Bir servisin bir sunucu ile ilişkilendirilmesi mümkün olabiliyor.
* Sipariş sırasında girilen özelliklerin eklenmesi aşamasına geçilir.
  * Servis özellik tiplerinden `encrypted` olanların listesi elde edilir.
  * İlgili girilen özellik encrypted bir özellik ise girilen değer `encrypt` edilir.
  * Elde edilen değer sipariş özelliği olarak eklenir.
* Siparişin isim bilgisi belirlenir.
  * Servisin adı doğrudan alınır.
  * Eğer varsa servise ait `settingID` bilgisine ait detaylara da bakılır.
    * servis özellik tiplerine bakarak bu ayar bilgisine ait detaylar elde edilir.
    * İlgili özellik `encrypted` durumdaysa bilgi `decrypt` edilir ve bilgi boş değilse servis adı ile birleştirilir. Servis Adı (Özellik İçeriği) formatında.
  * Elde edilen başlık bilgisi sipariş `title` bilgisine kaydedilir.
* Sipariş için start fonksiyonu tetiklenir ve sipariş için şu işlemler yapılır;
  * `$paymentID` değişleni 0'dır. `$paid`, `$genbill` ve `$prov` bilgileri formdan alınmıştır. `$sendmail` bilgisi false olarak gönderilir.
  * `$paid` true ise $order_status bilgisi `pending-provision` değilse `pending-payment` olarak set edilir.
  * `$paid` true ise $queue_status bilgisi `pending` değilse `pending-payment` olarak set edilir.
  * sipariş için ödeme seçenekleri varsa ve ana siparişse yani addon siparişi değilse aynı zamanda `$genbill` true ise;
    * Yeni bir `OrderBill` oluşturulur.
      * `orderID`, ve `paycurID` bilgisi siparişten doğrudan alınır. `type` bilgisi ise parametre olarak gelir. `onetime` ya da `recurring` olarak gelir.
      * `billID` bilgisi rasgele 7 basamaklı bir sayı olarak üretilir.
      * `dateStart` olarak hesaplanan `$dateStart` değişkeni kullanılır.
      * `dateEnd` ise `$dateStart` ve siparişe ait `period` bilgisi kullanılarak hesaplanır. Periyot bilgisi ay döngüsünü ifade eder. Yani 5 ise 5 ay anlamındadır. Buna göre `dateEnd` bilgisi hesaplanmış olur.
      * `dateDue` olarak `$dateStart` değişkeni dikkate alınır. Sipariş başlangıç tarihi aynı zamanda son ödeme tarihi olarak değerlendirilir.
      * `amount` bilgisi siparişe ait `price` bilgisi kullanılarak tanımlanır. Eğer sipariş için bir `discount` varsa bu indirim oranı ile `$amount * (1 - $discount)` formülü ile hesaplama yapılarak kaydedilir.
      * `xamount` bilgisine ise eklenen sipariş para birimi ana para biriminden farklı ise ana para birimi özelinde ne kadar olduğunu saklamak amacıyla kullanılır. Örneğin ana para birimi TL ise ve dolar kuru ise 30 ise bu durumda amount 10 USD ise xamount 300 TL olacaktır.
      * `paymentID` bilgisi ise `$paymentID` değişkeni üzerinden kaydedilir.
      * `$paid` true ise
        * `status` bilgisi `paid` olarak kaydedilir.
        * `datePayed` bilgisi şuan olarak kaydedilir.
        * `$paymentID` bilgisi varsa `paymentID` olarak kaydedilir.
        * Bu aşamada `type` bilgisi `recurring` ise `createNext` fonksiyonu daha önce çalışırılıyormuş ama iptal edilmiş. Gerekçesinin ne olduğuna daha sonra bakılacak.
      * `xamount` bilgisi `amount` bilgisi ve ilgili `paycurID` bilgisi için kullanılan `ratio` bilgisi kullanılarak hesaplanır ve kaydedilir.
  * Servis için kurulum ücreti varsa yani 0'dan büyükse ve `$genbill` true ise;
    * `onetime` tipinde yeni bir `OrderBill` oluşturulur.
      * aynı şekilde, `orderID` ve `paycurID` bilgileri siparişten alınır. `billID` ise random bir şekilde üretilir.
      * `dateStart` ve `dateEnd` bilgileri siparişin `dateStart` bilgisi dikkate alınarak kaydedilir. `dateDue` bilgisi de siparişin `dateStart` bilgisi dikkate alınarak kaydedilir.
      * `amount` bilgisi servis kurulum maliyeti dikkate alınarak ve sipariş indirim oranı varsa ona göre hesaplanarak kaydedilir.
      * `xamount` bilgisi de ilgili para birim kuruna göre hesaplanarak kaydedilir.
      * `paymentID` bilgisi ise `$paymentID` değişkeni üzerinden kaydedilir.
      * `description` bilgisi `İlk Ödeme` olarak kaydedilir.
      * `$paid` true ise
        * `status` bilgisi `paid` olarak kaydedilir.
        * `datePayed` bilgisi şuan olarak kaydedilir.
        * `$paymentID` bilgisi varsa `paymentID` olarak kaydedilir.
        * Bu aşamada `type` bilgisi `recurring` ise `createNext` fonksiyonu daha önce çalışırılıyormuş ama iptal edilmiş. Gerekçesinin ne olduğuna daha sonra bakılacak.
      * `xamount` bilgisi `amount` bilgisi ve ilgili `paycurID` bilgisi için kullanılan `ratio` bilgisi kullanılarak hesaplanır ve kaydedilir.
  * Servis için `moduleID` seçilmiş ise ve sipariş ana bir sipariş ise addon siparişi değilse;
    * servis için `provisionType` bilgisi `auto` ve `$prov` bilgisi true ise;
      * modül komut kuyruğuna yeni iş kaydı eklenir, yani auto provision uygulanmış olur.
        * komut olarak `create`
        * status olarak `$queue_status` değişkenine ait bilgi
        * ve `$paymentID` bilgisi gönderilir.
    * diğer durum için manual provision uygulanır;
      * `orderstatus` isminde bir job oluşturulur. `orderStatus` bilgisi `pending-provision` olarak ayarlanır. Diğer bilgiler de set edildikten sonra job start edilir.
    * Her iki durumda da `$order_status` değişkeni kullanılarak `setOrderStatus` fonksiyonu çağrılır.
      * `order_status` bilgisi `active` ise ve sipariş durumu `pending-provision` ya da `pending-payment` ise;
        * Servis için `templateID` bilgisi tanımlanmış ise;
          * İlgili `Email_template` template tetiklenir.
        * Servis için `notifyOnOrderDepID` tanımlanmışsa, yani sipariş oluştuğunda ilgili departmanı bilgilendir aktif ise;
          * İlgili departman için `notifyNewOrder` fonksiyonu tetiklenir.
      * `order_status` bilgisi `suspended` ise ve sipariş durumu `active` ise;
        * 17 numaralı `Email_template` template tetiklenir.
        * İlgili modül için `suspend` komutunu çalıştırması için modül iş kuyruğuna ekleme yapılır.
      * `order_status` bilgisi `inactive` ise ve sipariş durumu `active` ya da `suspended` ise;
        * 23 numaralı `Email_template` template tetiklenir.
        * İlgili modül için `terminate` komutunu çalıştırması için modül iş kuyruğuna ekleme yapılır.
      * `order_status` bilgisi `active` ise ve sipariş durumu `suspended` ise;
        * 18 numaralı `Email_template` template tetiklenir.
        * İlgili modül için `unsuspend` komutunu çalıştırması için modül iş kuyruğuna ekleme yapılır.
      * `order_status` bilgisi `deleted` ise;
        * 19 numaralı `Email_template` template tetiklenir.
      * Siparişe ait eklenti (addon) siparişlerinin de `status` bilgisi aynı şekilde `order_status` olarak güncellenir.
      * Siparişe ait `status` bilgisi de `order_status` olarak güncellenir.
  * Servis için `moduleID` seçilmemişse yani `no module` durumunda ise;
    * `$paid` true ise;
      * Sipariş için `setOrderStatus` fonksiyonu `active` parametresi ile çalıştırılır.
    * `$paid` true değilse;
      * `orderstatus` isminde bir job oluşturulur. `orderStatus` bilgisi `active` olarak ayarlanır. Diğer bilgiler de set edildikten sonra job start edilir.
  * `post-provision commands` aşamasına geçilir.
    * Servise ait `moduleCmd` bilgisi boş değilse;
      * addon bir siparişse ona göre yoksa ana siparişe göre işleme devam edilir.
      * İlgili servis için `provisionType` bilgisi `auto` ise ve `$prov` true ise;
        * İlgili servise ait `moduleCmd` komutu `$queue_status` bilgisi ile birlikte ve `$paymentID` bilgiside kullanılarak modül komut kuyruğuna ekleme yapılır.
  * Siparişe ait `setTitle` fonksiyonu tetiklenir ve sipariş adı tespit edilerek kaydedilir.
  * `$sendmail` bilgis true ise;
    * 14 numaralı `Email_template` template tetiklenir.
* Siparişe ait `setTitle` fonksiyonu tetiklenir ve sipariş adı tespit edilerek kaydedilir.
* Sipariş detay sayfasına yönlendirme yapılır.

## Yeni Alanadı Siparişi Ekleme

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
