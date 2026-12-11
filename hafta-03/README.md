# Hafta 03 · Sıra sende!

**Büyükçekmece BİLSEM · Yapay Zekâ Atölyesi · 7–13 Aralık 2026**

Her görev için başlıktaki Python dosyasını aç. Kodunu dosyanın sonuna yaz ve programını çalıştırarak kontrol et.

## ⭐ 1. [Sınıf listesi](soru1_sinif_listesi.py) · Başlangıç

Beş arkadaşının adını bir listeye yaz. `for` döngüsüyle listedeki herkesi ayrı bir satırda selamla. Örneğin listede Ece varsa ekranda `Merhaba Ece!` yazsın.

**İpucu** 💡 Listeye `arkadaslar` adını verirsen döngüyü `for isim in arkadaslar:` satırıyla başlatabilirsin.

## ⭐⭐ 2. [Not ortalaması](soru2_not_ortalamasi.py) · Orta

Bir döngüyle kullanıcıdan beş not al ve her notu bir listeye ekle. Beş notun **ortalamasını**, **en yüksek notu** ve **en düşük notu** ekrana yazdır.

**İpucu** 💡 Döngüyü beş kez çalıştırmak için `range(5)`, her notu listeye eklemek için `append()` kullanabilirsin.

**Kontrol** · Sırayla 75, 90, 60, 85 ve 100 girdiğinde ortalama 82, en yüksek not 100, en düşük not 60 olmalı.

## ⭐⭐⭐ 3. [Tahmin oyunu+](soru3_tahmin_oyunu.py) · Meydan okuma

Sayı tahmin oyununda oyuncuya **en fazla 5 tahmin hakkı** ver. Oyuncu sayıyı bulduğunda oyunu bitir. Beşinci tahmini de yanlışsa `Kaybettin! Sayı ... idi` mesajını göster. Üç noktanın yerine doğru sayıyı yazdır.

**İpucu** 💡 `while` yerine `for deneme in range(1, 6):` kullanabilirsin.

**Kontrol** · Sayıyı beşinci denemede doğru tahmin ettiğinde kaybetme mesajı çıkmamalı. Beş yanlış tahminden sonra oyun altıncı bir tahmin istememeli.
