# Çalışma Şekli (Optimizasyonlar)

## Optimizasyon 1: Yüz algılama gerçekleştikten sonra yüksek doğruluğu sağlamak amacıyla, ayrıca yüzdeki gözlerin algılanması işlemi gerçekleştirilmektedir. Bu amaçla yüzün sağ ve sol yarısı ayrı ayrı incelenmektedir. Eğer yüzün hem sağ hem de sol yarısında göz algılanması başarılı olduysa yüz algılama işleminin başarılı olduğu kabul edilir. Aksi halde (en az bir gözün algılanması başarısız olmuşsa) yüz algılama başarısız olmuş demektir.

## Optimizasyon 2: Optimizasyon 1’de algılanan sağ ve sol gözün merkez koordinatlarına göre; gözler yatay eksende hizalanacak şekilde yüz resmi döndürülür. Böylece daha düzgün bir yüz resmi elde edilmiş olur.

## Optimizasyon 3: Optimizasyon 2’de hizalanmış yüz resminin bütününe histogram eşitleme işlemi uygulanır. Sonrasında sağ ve sol yüze ayrı ayrı histogram eşitleme işlemi uygulanır. Böylece sağ yüz ile sol yüz arasındaki aydınlık veya karanlık farkı minimuma indirilir.

## Optimizasyon 4: Optimizasyon 3'te histogram eşitleme işlemine tabi tutulan yüz resmine, gürültüleri (parazit) minimuma indirmek amaçlı filtre uygulanır. Böylece daha homojen, yumuşak geçişli bir imge elde edilir.

## Optimizasyon 5: Optimizasyon 4'te filtre uygulanmış resime elipssel maske uygulanır. Böylece gürültü sayılabilecek saç, sakal vb. elimine edilmiş olur ve ayrıca bütün yüz resimlerinde belli bir standartlaşma sağlanmış olur.
