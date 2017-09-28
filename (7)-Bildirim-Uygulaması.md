Bildirim uygulaması 2 kısımdan oluşmaktadır; sunucu kısmı ve istemci kısmı. Sunucu kısmı da kendi içerisinde iki modüle ayrılmakta: istemcilerin kaydını sağlayan modül ve istemcilere bildirim gönderen modül.

Uygulama akış diyagramı aşağıdaki gibidir:

![Uygulama akış diyagramı](http://images.imagebam.com/ca/d7/c9/e81a16611541383.png)

Bildirim isteği Notifier sınıfı ile HTTP Post metodu üzerinden yapılmaktadır.

Bildirim kirliliği yaşanmaması amacıyla tespit edilen kişi(ler)in aynı olması durumunda bildirimler arası zaman gecikmesi eklenmiştir.

Örneğin; bir kişi tespit edildiği zaman, zamanı önceden belirlenmiş sayaç geri saymaya başlar, şayet o kişi sayaç bitmeden bir daha tespit edilirse, bildirim kuyrukta bekler; sayacın bitişinde kuyruktaki yine o kişiye ait bildirim, sayaç tekrar kurularak gönderilir.