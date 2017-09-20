# Özet

Örnek çalışma senaryosu aşağıda belirtildiği gibidir. Bu senaryoda; sunucuya, istemci(ler)den (tercihen kamera özelliğine sahip Android cihaz(lar)) vidyo akışı, vidyo sunucu (tercihen Wowza Media Server) üzerinden gönderilir. Sunucuda işlemeye tabi tutulan vidyo akışı(ları)ndaki yüzler tespit edilir; veritabanında eşleşme var ise istemci cihazlara (tercihen Android cihaz) aranan kişi(ler)in tespit edildiğine dair bildirim(ler) yollanır (tercihen Google'ın Firebase Mesaj Servisi.).

![Çalışma şeması](http://images.imagebam.com/7c/d0/1b/b25f22602929443.png)

# İstemci(ler)

Android cihaz(lar)dan vidyo akışı sağlamak adına, [libstreaming](https://github.com/fyhertz/libstreaming) vidyo akış kütüphanesi kullanılacaktır.

# Vidyo sunucu

Vidyo sunucu olarak Wowza Media Server tercih edilmiştir.

# Wowza Media Server Kurulum ve Ayarlar

