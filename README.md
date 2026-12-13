# Korelasyon ve Doğrusal Regresyon

C++ konsol uygulaması, CSV satırlarını karıştırıp veriyi %70 eğitim ve %30 test olarak ayırır. Eğitim verisinde yaş, VKİ ve tansiyonun hedef sütunla Pearson korelasyonunu hesaplar. Mutlak korelasyonu en yüksek değişkenle basit doğrusal regresyon kurar ve her bölüm için hata kareleri toplamını (SSE) raporlar. Rastgele bölme nedeniyle sonuçlar çalıştırmalar arasında değişebilir.

## Örnek veri

Proje kökünde `veriseti.csv` oluşturup aşağıdaki sentetik satırları kaydedin. Program başlık satırını atlar, noktalı virgülle ayrılmış dört sayısal sütun okur ve en fazla 1.000 veri satırı için alan ayırır. Gerçek ölçümlerin bulunduğu yerel CSV Git tarafından yok sayılır.

```csv
yas;vki;tansiyon;hastalik_seviyesi
21;20,5;103;15
27;22,4;108;23
33;24,1;115;38
39;25,2;120;42
45;26,7;124;58
51;27,9;131;64
57;29,3;137;80
63;31,2;142;92
```

## Derleme ve çalıştırma

GCC bulunan bir Windows ortamında, proje kökünde şu komutları çalıştırın.

```powershell
g++ -std=c++17 Kaynak_Kod.cpp -o istatistik.exe
.\istatistik.exe
```

`egitim_tahmin.txt` ve `test_tahmin.txt` dosyalarının her satırında gerçek hedef değeri ile modelin tahmini yer alır.
