# Hafta 01 · Yapay Zekâ ile Tanışıyoruz

Büyükçekmece BİLSEM · Yapay Zekâ Atölyesi

**Son teslim tarihi: 7 Ocak 2027 Perşembe**

**Ders sunumu:** [Yapay Zekâ ile Tanışıyoruz (PDF)](sunum-yapay-zeka-ile-tanisiyoruz.pdf)

## Bu hafta neler öğrendik?

- **Yapay zekâ nedir?** Bilgisayarın insan gibi karar vermesini, örneklerden öğrenmesini sağlayan programlar.
- **Kural mı, öğrenme mi?** Bazı programlar bizim yazdığımız kurallarla çalışır, bazıları ise verilerden kendisi öğrenir.
- `print()` ekrana yazar, `input()` kullanıcıdan bilgi alır.
- **Değişken**, bilgiyi saklayan etiketli bir kutudur: `isim = "Zeki"`
- `input()` her zaman metin verir. Hesap yapmak için `int()` ile sayıya çeviririz.
- `//` bölümün tam kısmını, `%` kalanı verir: `17 // 5` → `3`, `17 % 5` → `2`

```python
isim = input("Adın ne? ")
dogum_yili = int(input("Hangi yıl doğdun? "))
print("Merhaba", isim)
print("Bu yıl", 2026 - dogum_yili, "yaşına giriyorsun.")
```

### Sık yapılan hatalar

| Hata | Neden olur? | Çözüm |
| --- | --- | --- |
| `NameError: name 'prnt' is not defined` | Komut yanlış yazılmış | `print` yaz |
| `SyntaxError: unterminated string literal` | Tırnak kapatılmamış | Metni `"` ile aç ve kapat |
| `TypeError: can only concatenate str (not "int") to str` | Metin ile sayı `+` ile birleştirilmiş | Virgül kullan ya da `int()` ile çevir |

## Haftanın ödevi

### ⭐ Soru 1 · Robot tanıtım kartı

`print` ile en az 5 satırlık bir robot resmi çiz. Robotunun adını bir değişkende sakla. Sonra robotun adını, yaşını ve en sevdiği şeyi yazdır.

**İpucu** 💡 `robot_adi = "Zeki"` yazıp `print("Benim adım", robot_adi)` ile kullanabilirsin.

**Kontrol** · Ekranda robot resmi ve altında üç satır bilgi görünmeli. Değişkendeki adı değiştirince yazılan ad da değişmeli.

Dosya: `soru1_robot_tanitim_karti.py`

### ⭐⭐ Soru 2 · Alışveriş hesaplayıcı

Kullanıcıdan ürün adını, fiyatını, adedini ve ödediği parayı al. Toplam tutarı ve para üstünü yazdır.

**İpucu** 💡 Fiyat, adet ve ödenen parayı `int()` ile sayıya çevir. `toplam = fiyat * adet`

**Kontrol** · Fiyat 15, adet 4, ödenen 100 girersen toplam 60, para üstü 40 çıkmalı.

Dosya: `soru2_alisveris_hesaplayici.py`

### ⭐⭐ Soru 3 · Pizza paylaşımı

Kullanıcıdan pizzanın dilim sayısını ve kişi sayısını al. Kişi başına kaç dilim düştüğünü ve kaç dilim arttığını yazdır.

**İpucu** 💡 Kişi başı için `//`, artan dilim için `%` kullan.

**Kontrol** · 17 dilim ve 5 kişi girersen kişi başı 3 dilim, artan 2 dilim çıkmalı.

Dosya: `soru3_pizza_paylasimi.py`

### ⭐⭐⭐ Soru 4 · Yaş hesaplayıcı

Kullanıcıdan doğum yılını al. Bu yıl kaç yaşına girdiğini ve yaklaşık kaç gün yaşadığını yazdır.

**İpucu** 💡 `yas = 2026 - dogum_yili`, gün için `yas * 365`

**Kontrol** · 2014 girersen 12 yaş ve yaklaşık 4380 gün çıkmalı.

Dosya: `soru4_yas_hesaplayici.py`

## Nasıl çalışacaksın?

1. Soruları önce `ilk-cozum` klasöründeki dosyalarda çöz ve VS Code'da çalıştır.
2. Sonra her soruyu **kopyalamadan**, kendin yeniden yazarak 5 kez tekrar et: `tekrar-1` … `tekrar-5` klasörleri.
3. Bitirince `TESLIM.md` dosyasını doldur ve `hafta-01` klasörünün tamamını kendi depona yükle.

Bu hafta toplam 24 Python dosyası yazacaksın (4 soru × 6).

Teslim adımları ana sayfadaki [Ödevini nasıl teslim edeceksin?](../README.md#ödevini-nasıl-teslim-edeceksin) bölümünde.
