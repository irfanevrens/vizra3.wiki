Yeni bir servis siparişi alanadı siparişinden farklı bir akışa sahiptir. Genel hatları ile ortak bir çok noktası bulunsa da yine de tür bakımından farklı değerlendirip ayrı bir şekilde analizi yapılacak.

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
  * `$payType` bilgisi `free` ya da `onetime` ise siparişin bitiş tarihi belirlenmelidir. Bitiş tarihi belirlenirken başlangıç tarih bilgisi kullanılır. 
    * Servis için bitiş tarihi `never` olarak işaretlendiyse geriye 0 dönülür. Bu bitiş tarihinin olmadığı anlamına gelir.