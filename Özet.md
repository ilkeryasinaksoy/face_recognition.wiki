# Özet

Bu projede değişen ortam koşullarını (ışık, gürültü) göz önüne alarak, sağlanan
vidyo akışındaki yüzleri algılayıp, veritabanındaki halihazırda eğitilmiş yüz verileri
ile karşılaştırıp, önyüz tanımanın(frontal face) gerçekleştirilmesi amaçlanmıştır.

Bu amaçla OpenCV görüntü işleme kütüphanesinin sağladığı Eigen Faces, Fisher Faces ve LBPH Faces yöntemlerinden özellikle değişen ışık koşullarına sağladığı yüksek töleranstan dolayı LBPH Faces yöntemi
tercih edilmiştir.
