# ROS 2 Humble Nedir?

## Nerede karşılaştım?

SUBÜ TETRA otonom araç ekibine katıldıktan sonra ROS 2 Humble ile karşılaştım. Ekip çalışmalarına hazırlanırken Ubuntu 22.04 ve ROS 2 Humble kurmamız istendi. Bu nedenle ROS 2 hakkında araştırma yapmaya başladım.

## Ne öğrendim?

ROS 2, robotların farklı yazılım ve donanım bileşenlerinin birbiriyle iletişim kurmasını sağlayan açık kaynaklı bir yazılım altyapısıdır.

ROS 2 Humble, Ubuntu 22.04 ile uyumlu bir ROS 2 sürümüdür.

ROS 2'nin temel kavramları şunlardır:

- Node: Robotun belirli bir görevini gerçekleştiren yazılım birimidir.
- Topic: Düğümler arasında veri aktarılmasını sağlar.
- Service: İstek ve cevap mantığıyla çalışır.
- Action: Uzun süren işlemlerin yürütülmesini sağlar.

Otonom araçlarda ROS 2; sensör verilerinin işlenmesi, çevrenin algılanması ve motorların kontrol edilmesi gibi işlemlerde kullanılabilir.

## Örnek

ROS 2'de Talker ve Listener örneği ile iki düğümün nasıl haberleştiğini öğrendim.

Talker mesaj gönderir, Listener ise gönderilen mesajları dinler.

Talker komutu:

```bash
ros2 run demo_nodes_cpp talker
```

Listener komutu:

```bash
ros2 run demo_nodes_py listener
```

Bu örnek sayesinde ROS 2'de düğümler arasında veri aktarımının nasıl gerçekleştiğini anladım.

## Kaynak

[ROS 2 Humble Resmi Dokümantasyonu](https://docs.ros.org/en/humble/)
