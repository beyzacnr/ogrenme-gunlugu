ROS 2 Node Nedir?

Node Nedir?

ROS 2’de Node, belirli bir görevi yerine getiren bağımsız bir programdır.

Her Node farklı bir işlemi gerçekleştirir. Örneğin:

* Sensör verilerini okumak.
* Motorları kontrol etmek.
* Kameradan görüntü almak.
* Robotun hareketini sağlamak.

Node’lar Nasıl Çalışır?

ROS 2’de birden fazla Node birbiriyle iletişim kurarak çalışabilir.

Örneğin otonom bir kara aracında:

* Kamera Node’u görüntü alır.
* Algılama Node’u çevreyi analiz eder.
* Kontrol Node’u aracın hareketini yönetir.

Örnek Komutlar

Node’ları listelemek için:

ros2 node list

Çalışan bir Node hakkında bilgi almak için:

ros2 node info /node_adi

Ne Öğrendim?

ROS 2’de Node kavramını ve robot sistemlerinde farklı görevlerin bağımsız Node’lar tarafından gerçekleştirildiğini öğrendim.
