# Özet

Örnek çalışma senaryosu aşağıda belirtildiği gibidir. Bu senaryoda; sunucuya, istemci(ler)den (tercihen kamera özelliğine sahip Android cihaz(lar)) vidyo akışı, vidyo sunucu (tercihen Wowza Media Server) üzerinden gönderilir. Sunucuda işlemeye tabi tutulan vidyo akışı(ları)ndaki yüzler tespit edilir; veritabanında eşleşme var ise istemci cihazlara (tercihen Android cihaz) aranan kişi(ler)in tespit edildiğine dair bildirim(ler) yollanır (tercihen Google'ın Firebase Mesaj Servisi.).

![Çalışma şeması](http://images.imagebam.com/7c/d0/1b/b25f22602929443.png)

# Vidyo sunucu

Vidyo sunucu olarak Wowza Media Server tercih edilmiştir.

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
