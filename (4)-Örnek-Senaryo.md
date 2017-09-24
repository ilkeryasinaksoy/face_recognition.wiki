# Özet

Örnek çalışma senaryosu aşağıda belirtildiği gibidir. Bu senaryoda; sunucuya, istemci(ler)den (tercihen kamera özelliğine sahip Android cihaz(lar)) vidyo akışı, vidyo sunucu (tercihen Wowza Media Server) üzerinden gönderilir. Sunucuda işlemeye tabi tutulan vidyo akışı(ları)ndaki yüzler tespit edilir; veritabanında eşleşme var ise istemci cihazlara (tercihen Android cihaz) aranan kişi(ler)in tespit edildiğine dair bildirim(ler) yollanır (tercihen Google'ın Firebase Mesaj Servisi.).

![Çalışma şeması](http://images.imagebam.com/7c/d0/1b/b25f22602929443.png)

# Vidyo sunucu

Vidyo sunucu olarak Wowza Media Server tercih edilmiştir.

# Wowza Media Server Kurulum ve Ayarlar

Üyelik sayfasından üyelik oluşturulduktan sonra çıkan sayfadan veya Wowza'nın gönderdiği mail'deki linkten kullanılan işletim sistemine uygun kurulum dosyasını indirilir. [Windows](https://www.wowza.com/downloads/WowzaStreamingEngine-4-7-1/WowzaStreamingEngine-4.7.1-windows-installer.exe) [Linux](https://www.wowza.com/downloads/WowzaStreamingEngine-4-7-1/WowzaStreamingEngine-4.7.1-linux-x64-installer.run) [Mac](https://www.wowza.com/downloads/WowzaStreamingEngine-4-7-1/WowzaStreamingEngine-4.7.1-osx-installer.dmg)
Wowza'nın gönderdiği mail'deki lisans anahtarı ile kurulum gerçekleştirilir.
Kurulum bittikten sonra [http://localhost:8088/enginemanager/login.htm](http://localhost:8088/enginemanager/login.htm) adresine gidilir. Açılan sayfada kurulum aşağıdaki gibi gerçekleştirilir:
![Adım 1](http://images.imagebam.com/59/a7/c7/26e8b5605196783.png)
![Adım 2](http://images.imagebam.com/ee/f7/44/25e887605196813.png)
![Adım 3](http://images.imagebam.com/00/25/31/fe2c56605196833.png)
![Adım 4](http://images.imagebam.com/d1/c8/64/191168605528583.png)

Sonrasında [linkteki](http://www.wowza.com/downloads/tutorials/live/Application.xml) Application.xml dosyası /wowza/media/server/kurulum/dizini/conf/live/ klasörüne kopyalanır.

# İstemci(ler)

Android cihaz(lar)dan vidyo akışı sağlamak adına, [libstreaming](https://github.com/fyhertz/libstreaming) vidyo akış kütüphanesi tercih edilmiştir. Bu amaçla [libstreaming-example3](https://github.com/fyhertz/libstreaming-examples) kullanılacaktır. libstreaming-example3 uygulamasına ait ekran görüntüleri:

Ana ekran:
![Ana ekran](http://images.imagebam.com/b7/eb/67/d262be608478713.png)
Çözünürlük ve bit oranı seçim ekranı:
![Çözünürlük ve bit oranı seçim ekranı](http://images.imagebam.com/51/7a/b8/ebef8c608478753.png)
Vidyo akış ekranı:
![Vidyo akış ekranı](http://images.imagebam.com/0f/d3/05/bcfe12608478783.png)
Wowza Media Server anlık kontrol:
![Wowza Media Server anlık kontrol](http://images.imagebam.com/ae/9d/c8/06b1e3608479143.png)

# Vidyo akışının yüz tanıma uygulaması tarafından yakalanması
Vidyo akışının yakalanması için FrameReader sınıf örneğine vidyo akış ip adresi parametre olarak geçirilmelidir.

Örnek kullanım:
`FrameReader fr("rtmp://192.168.1.2:1935/live/test")`
