# Wowza Media Server Kurulumu ve Ayarlamaları

Üyelik sayfasından üyelik oluşturulduktan sonra çıkan sayfadan veya Wowza'nın gönderdiği mail'deki linkten kullanılan işletim sistemine uygun kurulum dosyasını indirilir. [Windows](https://www.wowza.com/downloads/WowzaStreamingEngine-4-7-1/WowzaStreamingEngine-4.7.1-windows-installer.exe) [Linux](https://www.wowza.com/downloads/WowzaStreamingEngine-4-7-1/WowzaStreamingEngine-4.7.1-linux-x64-installer.run) [Mac](https://www.wowza.com/downloads/WowzaStreamingEngine-4-7-1/WowzaStreamingEngine-4.7.1-osx-installer.dmg)
Wowza'nın gönderdiği mail'deki lisans anahtarı ile kurulum gerçekleştirilir.
Kurulum bittikten sonra [http://localhost:8088/enginemanager/login.htm](http://localhost:8088/enginemanager/login.htm) adresine gidilir. Açılan sayfada kurulum aşağıdaki gibi gerçekleştirilir:
![Adım 1](http://images.imagebam.com/59/a7/c7/26e8b5605196783.png)
![Adım 2](http://images.imagebam.com/ee/f7/44/25e887605196813.png)
![Adım 3](http://images.imagebam.com/00/25/31/fe2c56605196833.png)
![Adım 4](http://images.imagebam.com/d1/c8/64/191168605528583.png)

Sonrasında [linkteki](http://www.wowza.com/downloads/tutorials/live/Application.xml) Application.xml dosyası /wowza/media/server/kurulum/dizini/conf/live/ klasörüne kopyalanır.