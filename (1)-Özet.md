# OpenCV

OpenCV (Open Source Computer Vision), esasen gerçek zamanlı bilgisayarlı görme amaçlı programlama işlevlerini içeren bir gerçek zamanlı (realtime) görüntü işleme kütüphanesidir.

Başlangıçta Intel tarafından geliştirilen bu kütüphane daha sonra Willow Garage tarafından desteklendi ve şu anda Itseez tarafından geliştirilmektedir. Kütüphane çapraz platform (cross-platform) olup, açık kaynak BSD lisansı altında ücretsiz kullanıma sunulmuştur.
OpenCV projesi resmi olarak 1999 yılında başlatılmıştı; CPU yoğunluklu uygulamaları ilerletmek için bir Intel araştırma girişimi idi. Projeye ana katkıyı, Intel Rusya’da bir dizi optimizasyon uzmanının yanı sıra Intel’in Performans Kütüphanesi Ekibi (Intel’s Performance Library Team) sağladılar.

# Proje Tanımı
Bu projede değişen ortam koşullarını (ışık, gürültü) göz önüne alarak, sağlanan
vidyo akışındaki yüzleri algılayıp, veritabanındaki halihazırda eğitilmiş yüz verileri
ile karşılaştırıp, önyüz tanımanın(frontal face) gerçekleştirilmesi amaçlanmıştır.

Bu amaçla OpenCV görüntü işleme kütüphanesinin sağladığı Eigen Faces, Fisher Faces ve LBPH Faces yöntemlerinden özellikle değişen ışık koşullarına sağladığı yüksek töleranstan dolayı LBPH Faces yöntemi
tercih edilmiştir.
