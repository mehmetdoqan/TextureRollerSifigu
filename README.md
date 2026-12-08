# Doku Merdanesi
https://mehmetdoqan.github.io/TextureRollerSifigu/

Oyun hamuru ve kil için desenli doku merdanesi (texture roller) tasarlayan, tarayıcıda çalışan tek sayfalık bir uygulama. Tasarlanan merdane ve sapı 3D yazıcıda basmak için STL olarak indirilir.

## Özellikler

- **86 hazır desen**, 4 grupta: Geometrik, Doğa, Yüzey, Motifler. Desenler merdanenin çevresinde dikişsiz döner.
- **Yazı:** düz yazılır, merdane otomatik aynalanır, hamurda okunur çıkar.
- **Resim:** kendi çiziminden ya da logondan doku yapılır.
- **Çizim:** hamur önizlemesinin üzerine fareyle ya da parmakla çizilir.
- **Ölçüler:** çap, uzunluk, desen derinliği, kenar yumuşatma, kabartma ya da oyma seçimi.
- **Kalınlık halkaları:** hamuru hep aynı kalınlıkta bırakır.
- **Sap türleri:** sıkmalı sap (Clay Roller Tool V2 tarzı), delik (çubuk ya da kalem için), iki parçalı oklava sapı, çatal + pim, takmalı çatal, sabit sap.
- **Önizleme:** 3D olarak takılı ya da baskı düzeninde görülür. Hamurdaki iz ayrıca gerçekçi gölgeyle gösterilir.
- **İndirme:** her parça ayrı STL dosyası olarak bir zip içinde iner. Zip'te baskı notlarını içeren `okubeni.txt` de var.

## Kullanım

`index.html` dosyasını tarayıcıda açman yeterli; kurulum gerekmez. 3D önizleme için internet bağlantısı gerekir, çünkü three.js CDN'den yüklenir.

GitHub Pages açılırsa şu adresten de kullanılabilir: `https://mehmetdoqan.github.io/TextureRollerSifigu/`

## Baskı ipuçları

- Merdaneyi dik bas (ekseni yukarı bakacak şekilde); destek gerekmez. 0,12–0,16 mm katman yüksekliği ve en az 3 duvar önerilir.
- Saplar düz yatırılarak basılır. Esneyen saplar (sıkmalı sap, takmalı çatal) için PETG önerilir.
- Yapışmayı önlemek için oyun hamuruna mısır nişastası, kile talk serp.
