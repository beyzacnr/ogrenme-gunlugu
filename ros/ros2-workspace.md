ROS 2 Workspace (Çalışma Alanı)

Workspace Nedir?

ROS 2 Workspace, ROS 2 projelerimizi geliştirmek, düzenlemek ve derlemek için kullandığımız çalışma klasörüdür.

Bu klasör içerisinde paketler (packages) bulunur.

Workspace Ne İşe Yarar?

* ROS 2 paketlerini bir arada tutar.
* Projelerin düzenli olmasını sağlar.
* Kodların derlenmesini sağlar.
* Geliştirilen paketlerin çalıştırılmasına yardımcı olur.

Workspace Nasıl Oluşturulur?

Öncelikle çalışma klasörü oluşturulur:

mkdir -p ~/ros2_ws/src

Workspace klasörüne geçilir:

cd ~/ros2_ws

Workspace Nasıl Derlenir?

ROS 2 paketlerini derlemek için:

colcon build

Derleme sonrasında ortamı tanıtmak için:

source install/setup.bash

Otonom Kara Aracında Kullanımı

TETRA otonom kara aracı projesinde Workspace içerisinde:

* Kamera paketleri
* Sensör paketleri
* Algılama paketleri
* Kontrol paketleri

bulunabilir.

Bu paketler birlikte çalışarak aracın otonom hareket etmesini sağlar.

Neden Önemlidir?

* Proje dosyalarını düzenli tutar.
* Birden fazla ROS 2 paketinin yönetilmesini kolaylaştırır.
* Geliştirme ve test süreçlerini hızlandırır.
