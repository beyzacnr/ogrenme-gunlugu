ROS 2 Launch Files

Launch Files Nedir?

ROS 2 Launch Files, birden fazla Node’u aynı anda başlatmak ve yönetmek için kullanılan dosyalardır.

Genellikle Python dili kullanılarak hazırlanır.

Launch Files Ne İşe Yarar?

* Birden fazla Node’u aynı anda çalıştırır.
* Node’ların başlatılmasını kolaylaştırır.
* Parametreleri ve ayarları yönetir.
* Robot sistemlerinin düzenli çalışmasını sağlar.

Otonom Kara Aracında Kullanımı

Bir otonom kara aracında:

* Kamera Node’u başlatılır.
* Lidar Node’u başlatılır.
* Algılama Node’u başlatılır.
* Kontrol Node’u başlatılır.

Bütün bu Node’lar tek bir Launch dosyası ile çalıştırılabilir.

Örnek Komutlar

Bir Launch dosyasını çalıştırmak için:

ros2 launch paket_adi dosya_adi.launch.py

Çalışan Node’ları listelemek için:

ros2 node list

Neden Önemlidir?

* Sistemin tek komutla başlatılmasını sağlar.
* Zaman kazandırır.
* Birden fazla Node’un birlikte çalışmasını kolaylaştırır.
* Otonom robot sistemlerinin yönetimini kolaylaştırır.
