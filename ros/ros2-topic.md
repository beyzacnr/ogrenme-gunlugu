ROS 2 Topic Nedir?

Topic Nedir?

ROS 2’de Topic, robot üzerindeki farklı Node’ların birbirleriyle veri alışverişi yapmasını sağlayan iletişim yöntemidir.

Topic sistemi Publisher ve Subscriber mantığıyla çalışır.

Publisher Nedir?

Publisher, bir Topic üzerinden veri gönderen Node’dur.

Örneğin:

* Kameradan görüntü göndermek.
* Lidar sensöründen mesafe bilgisi göndermek.
* Sensör verilerini paylaşmak.

Subscriber Nedir?

Subscriber, bir Topic üzerinden gönderilen verileri alan Node’dur.

Örneğin:

* Kamera görüntüsünü almak.
* Lidar verilerini okumak.
* Sensör bilgilerini işlemek.

Otonom Kara Aracında Kullanımı

Bir otonom kara aracında:

* Kamera Node’u görüntüleri yayınlar.
* Algılama Node’u görüntüleri alır ve analiz eder.
* Kontrol Node’u gerekli hareket komutlarını oluşturur.

Örnek ROS 2 Komutları

Topic listesini görmek için:

ros2 topic list

Bir Topic hakkında bilgi almak için:

ros2 topic info /topic_adi

Topic üzerinden akan verileri görmek için:

ros2 topic echo /topic_adi

Ne Öğrendim?

ROS 2 Topic yapısının Node’lar arasında veri aktarımını sağladığını, Publisher’ın veri gönderdiğini ve Subscriber’ın veri aldığını öğrendim.
