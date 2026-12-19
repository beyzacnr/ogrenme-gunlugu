ROS 2 Action Nedir?

Action Nedir?

ROS 2’de Action, uzun süren görevleri gerçekleştirmek ve bu görevlerin durumunu takip etmek için kullanılan iletişim yöntemidir.

Action sayesinde bir görev devam ederken geri bildirim alınabilir ve gerektiğinde görev iptal edilebilir.

Action Nasıl Çalışır?

Action üç temel bölümden oluşur:

* Goal: Gerçekleştirilmesi istenen görevdir.
* Feedback: Görev devam ederken gönderilen bilgilerdir.
* Result: Görev tamamlandığında gönderilen sonuçtur.

Otonom Kara Aracında Kullanımı

Bir otonom kara aracında:

* Araca belirli bir hedef noktaya gitme görevi verilir.
* Araç hedefe doğru hareket eder.
* Hareket sırasında konumu ve ilerleme durumu takip edilir.
* Hedefe ulaştığında görev sonucu bildirilir.

Action ile İlgili Örnek Komutlar

Action listesini görmek için:

ros2 action list

Action hakkında bilgi almak için:

ros2 action info /action_adi

Action türünü öğrenmek için:

ros2 action type /action_adi

Ne Öğrendim?

ROS 2 Action yapısının uzun süren görevlerde kullanıldığını, görev sırasında geri bildirim sağladığını ve görevlerin sonucunun takip edilebildiğini öğrendim.
