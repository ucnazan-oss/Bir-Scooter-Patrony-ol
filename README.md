# Bir Scooter Patronu Ol

**Mobil tarayıcıda oynanabilir 3D scooter işletme prototipi.**

## Oyunda bulunanlar
- Three.js ile oluşturulmuş 3D şehir ve Kadıköy temalı sokak çevresi
- Mobil dokunmatik gaz, fren ve yön kontrolleri
- Takip kamerası ve birinci şahıs kamera
- Hamsi TAG yolculuk çağrısı: yolcuyu al, hedefe bırak, ücret kazan
- Para, batarya ve itibar göstergeleri
- Garaj ekranı: batarya yükseltmesi, motor yükseltmesi, bakım ve şarj
- Basit trafik araçları, çevre tabelaları ve değişen maç günü durumu
- Oyun ilerlemesini cihazın tarayıcısında saklama

## Oynama
1. GitHub Pages yayını tamamlandığında şu adresi aç: https://ucnazan-oss.github.io/Bir-Scooter-Patrony-ol/
2. İlk yüklemede internet bağlantısı gerekir; Three.js jsDelivr üzerinden yüklenir.
3. Telefonu yatay kullanmak daha rahat kontrol sağlayabilir.

## Kontroller
- SOL / SAĞ: scooter yönü
- GAZ: hızlan
- FREN: yavaşla
- KAMERA: kamera açısını değiştir
- HAMSI TAG: yolculuk çağrısı al
- GARAJ: yükseltme, bakım ve şarj

## Geliştirme durumu
Bu, test edilebilir bir tarayıcı prototipidir; henüz tamamlanmış bir açık dünya oyunu veya Android APK değildir. Şehir, araç ve trafik şu anda büyük ölçüde prosedürel/geometrik öğelerle oluşturulmuştur. Gerçekçi lisanslı scooter varlığı, animasyonlu yayalar, gelişmiş trafik yapay zekâsı, gerçek stadyum görevleri, ses tasarımı ve Android paketleme sonraki geliştirme aşamalarıdır.

## Yayınlama
.github/workflows/pages.yml dosyası main dalına her gönderimde GitHub Pages dağıtımını başlatır. Gerekirse depo ayarlarında Settings → Pages → Build and deployment → Source: GitHub Actions seç.
