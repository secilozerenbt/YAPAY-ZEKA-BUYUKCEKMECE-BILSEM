# Hafta 03 · Listeler ve Döngüler: Veri Toplayan Zeki

Büyükçekmece BİLSEM · Yapay Zekâ Atölyesi

**Son teslim tarihi: 7 Ocak 2027 Perşembe**

**Ders sunumu:** [Listeler ve Döngüler (PDF)](sunum-listeler-ve-donguler.pdf)

## Bu hafta neler öğrendik?

- **Liste** birçok değeri sıralı saklar: `meyveler = ["elma", "muz", "çilek"]`
- Sıra numarası (indeks) 0'dan başlar: `meyveler[0]` ilk eleman, `meyveler[-1]` son elemandır.
- `len()` eleman sayısını, `append()` sona eklemeyi, `remove()` silmeyi, `count()` saymayı, `in` listede var mı sorusunu sağlar.
- `for` listedeki her eleman için tekrar eder. `range(1, 6)` → 1, 2, 3, 4, 5 sayılarını üretir; son sayı dahil değildir.
- `while` koşul doğru oldukça tekrar eder. `while True:` döngüsünden `break` ile çıkarız. Sonsuz döngüyü durdurmak için Terminal'de `Ctrl + C`.
- `sum()`, `max()`, `min()` ve `round()` ile veriden hızlıca sonuç çıkarırız.
- Yapay zekânın yakıtı veridir: veriyi toplamak, saklamak ve saymak ilk adımdır.

```python
boylar = [142, 150, 138, 155, 147]

toplam = 0
for boy in boylar:
    toplam = toplam + boy

print("Ortalama boy:", toplam / len(boylar), "cm")
print("En uzun:", max(boylar), "cm")
```

### Sık yapılan hatalar

| Hata | Neden olur? | Çözüm |
| --- | --- | --- |
| `IndexError: list index out of range` | Listede olmayan bir indeks istenmiş | İki elemanlı listenin indeksleri 0 ve 1'dir |
| `AttributeError: 'list' object has no attribute 'add'` | Listelerde `add` yok | `append` kullan |
| `TypeError: unsupported operand type(s) for +: 'int' and 'str'` | Listedeki sayılar tırnaklı yazılmış | Sayıları tırnaksız yaz: `[3, 5]` |

## Haftanın ödevi

### ⭐ Soru 1 · Hava durumu günlüğü

7 günlük sıcaklıkları bir listeye yaz. Ortalamayı, en yüksek ve en düşük değeri ve ortalamanın üstündeki gün sayısını yazdır.

**İpucu** 💡 `sum`, `len`, `max`, `min` kullan. Ortalamanın üstündeki günleri saymak için `for` ile listeyi dolaş ve bir sayaç artır.

**Kontrol** · `[12, 15, 9, 14, 18, 11, 12]` için ortalama 13.0, en yüksek 18, en düşük 9, ortalamanın üstünde 3 gün çıkmalı.

Dosya: `soru1_hava_durumu_gunlugu.py`

### ⭐⭐ Soru 2 · Alışveriş listesi

`while` ile kullanıcıdan ürün iste, "bitti" yazılınca dur. Sonra listeyi numaralı yazdır: `1. süt`, `2. ekmek` …

**İpucu** 💡 Boş bir liste `[]` ile başla, ürünleri `append` ile ekle. Numara için `sira = 1` ile başlayıp her turda 1 artır.

**Kontrol** · süt, ekmek, peynir, bitti girersen ekranda 3 numaralı satır görünmeli. "bitti" listeye eklenmemeli.

Dosya: `soru2_alisveris_listesi.py`

### ⭐⭐⭐ Soru 3 · Zar istatistiği

`random` ile 100 kez zar at, sonuçları bir listede topla ve her sayının (1–6) kaç kez geldiğini yazdır.

**İpucu** 💡 `import random` ve `random.randint(1, 6)`. 100 kez dönmek için `for i in range(100):`, saymak için `count()`.

**Kontrol** · Altı sayının adetlerini topladığında 100 etmeli. Programı her çalıştırdığında sonuçlar biraz değişir.

Dosya: `soru3_zar_istatistigi.py`

### ⭐⭐ Soru 4 · Çarpım tablosu

Kullanıcıdan bir sayı al. `for` ve `range` kullanarak 1'den 10'a kadar çarpım tablosunu yazdır.

**İpucu** 💡 `range(1, 11)` yazmayı unutma; son sayı dahil değildir.

**Kontrol** · 7 girersen ilk satır `7 x 1 = 7`, son satır `7 x 10 = 70` olmalı.

Dosya: `soru4_carpim_tablosu.py`

## Nasıl çalışacaksın?

1. Soruları önce `ilk-cozum` klasöründeki dosyalarda çöz ve VS Code'da çalıştır.
2. Sonra her soruyu **kopyalamadan**, kendin yeniden yazarak 5 kez tekrar et: `tekrar-1` … `tekrar-5` klasörleri.
3. Bitirince `TESLIM.md` dosyasını doldur ve `hafta-03` klasörünün tamamını kendi depona yükle.

Bu hafta toplam 24 Python dosyası yazacaksın (4 soru × 6).

Teslim adımları ana sayfadaki [Ödevini nasıl teslim edeceksin?](../README.md#ödevini-nasıl-teslim-edeceksin) bölümünde.
