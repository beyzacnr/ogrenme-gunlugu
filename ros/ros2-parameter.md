ROS 2 Parameters (Parametreler)

Parameters Nedir?

ROS 2 Parameters, bir Node’un çalışma sırasında kullandığı ayarları ve değerleri tutmasını sağlar.

Bu değerler sayesinde Node’un davranışı değiştirilebilir.

Örneğin:

* Robotun hızı
* Kameranın çözünürlüğü
* Sensör hassasiyeti
* Motor gücü

Parameters Nasıl Çalışır?

ROS 2’de her Node kendi parametrelerine sahip olabilir.

Parametreler sayesinde programı yeniden yazmadan bazı ayarlar değiştirilebilir.

Örnek Kullanım

Otonom bir kara aracında:

* Motor Node’u aracın hızını belirler.
* Kamera Node’u görüntü çözünürlüğünü ayarlar.
* Kontrol Node’u aracın hareket ayarlarını kullanır.

Örnek Komutlar

Parametreleri listelemek için:

ros2 param list

Bir Node’un parametrelerini görmek için:

ros2 param list /node_adi

Bir parametrenin değerini görmek için:

ros2 param get /node_adi parametre_adi

Parametre değerini değiştirmek için:

ros2 param set /node_adi parametre_adi deger

Neden Önemlidir?

* Robot ayarlarını kolayca değiştirmeyi sağlar.
* Kodun tekrar yazılmasını önler.
* Otonom araçların farklı koşullara uyum sağlamasına yardımcı olur.
