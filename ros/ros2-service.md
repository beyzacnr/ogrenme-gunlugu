ROS 2 Service Nedir?

Service Nedir?

ROS 2’de Service, iki Node arasında istek (Request) ve cevap (Response) mantığıyla iletişim kurulmasını sağlayan yapıdır.

Topic’ten farklı olarak sürekli veri göndermez. Bir Node istek gönderir, diğer Node cevap verir.

Service Nasıl Çalışır?

Service iki temel bölümden oluşur:

* Client: İstek gönderen Node’dur.
* Server: İsteği karşılayıp cevap veren Node’dur.

Otonom Kara Aracında Kullanımı

Bir otonom kara aracında:

* Kontrol Node’u aracın mevcut hızını öğrenmek isteyebilir.
* İlgili Service’e istek gönderir.
* Server aracın hız bilgisini cevap olarak gönderir.

Örnek ROS 2 Komutları

Mevcut Service listesini görmek için:

ros2 service list

Bir Service hakkında bilgi almak için:

ros2 service info /service_adi

Service türünü öğrenmek için:

ros2 service type /service_adi

Ne Öğrendim?

ROS 2 Service yapısının istek-cevap mantığıyla çalıştığını, Client’ın istek gönderdiğini ve Server’ın cevap verdiğini öğrendim.
