# Bir Scooter Patronu Ol

Kadıköy esintili, mobil odaklı 3D scooter işletme oyunu. Proje hem tarayıcı prototipi hem de Android APK olarak derlenebilen yerel uygulama kabuğu içerir.

## Oyun özellikleri
- 3D şehir blokları, yollar, kaldırımlar, tabelalar ve Kadıköy bölgeleri
- Scooter sürüşü, dokunmatik gaz/fren/yön kontrolleri ve birinci/üçüncü şahıs kamera
- Hamsi TAG yolculukları: yolcuyu al, hedefe ulaştır, ücret kazan
- Hareket eden trafik araçları ve yürüyen yayalar
- Batarya, para ve itibar sistemi; cihazda yerel kayıt
- Garaj yükseltmeleri, bakım ve ücretli şarj istasyonları
- Stadyum alanı ve maç günlerinde stadyuma yolcu taşıma görevi
- Değişen gün ışığı

## Android APK
Android proje kökü bu depodadır. Uygulama yatay tam ekran çalışır; oyun arayüzü ve Three.js r160 3D motoru APK'nın içine paketlenir. Kurulumdan sonra oyun motorunu indirmek için internet gerekmez.

APK, GitHub Actions tarafından otomatik derlenir:
1. Depoda **Actions** sayfasını aç.
2. **Build Android APK** iş akışının başarılı olan son çalışmasını seç.
3. **Artifacts** bölümündeki **Bir-Scooter-Patronu-Ol-APK** dosyasını indir.
4. ZIP dosyasını açıp APK'yı Android telefona kur.

Bu, test amaçlı debug imzasıyla oluşturulan APK'dır; Play Store dağıtımı için imzalanmış release paketi değildir.

## Tarayıcı prototipi
GitHub Pages yayını etkinleştirilirse oyun tarayıcıda da çalıştırılabilir. Bu sürüm Three.js modülünü CDN'den yükler:
https://ucnazan-oss.github.io/Bir-Scooter-Patrony-ol/

## Geliştirme durumu
Bu sürüm oynanabilir temel sistemleri içerir ancak büyük ölçekli ticari açık dünya oyunu değildir. Araç, çevre, trafik ve yayaların önemli bölümü prosedürel düşük poligonlu modellerdir. Gelişmiş trafik davranışı, animasyonlar, lisanslı ayrıntılı araç modelleri, daha büyük harita ve ses tasarımı sonraki geliştirme hedefleridir.
