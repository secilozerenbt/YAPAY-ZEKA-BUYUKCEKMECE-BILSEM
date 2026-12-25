# Hafta 04 · Sözlükler ve Fonksiyonlar

Büyükçekmece BİLSEM · Yapay Zekâ Atölyesi

**Son teslim tarihi: 7 Ocak 2027 Perşembe**

**Ders sunumu:** [Sözlükler ve Fonksiyonlar (PDF)](sunum-sozlukler-ve-fonksiyonlar.pdf)

## Bu hafta neler öğrendik?

- **Sözlük** bilgileri `anahtar: değer` çiftleri olarak saklar: `yaslar = {"Elif": 12, "Can": 11}`
- Bir değere anahtarıyla ulaşırız: `yaslar["Elif"]` → 12
- Yeni çift eklemek için `yaslar["Ece"] = 13` yazarız. `len()` çift sayısını verir.
- `in` anahtarın sözlükte olup olmadığını sorar: `"Can" in yaslar` → `True`
- `for isim, yas in yaslar.items():` sözlükteki çiftleri sırayla gezer.
- **Fonksiyon**, bir işi yapan isimli kod paketidir. `def` ile tanımlar, adını ve parantezini yazarak çağırırız.
- Parantez içine verdiğimiz bilgiye **parametre** denir.
- `return` sonucu fonksiyonun çağrıldığı yere gönderir. Dönen sonucu yazdırabilir ya da başka bir hesapta kullanabiliriz.

```python
def selamla(isim):
    return "Merhaba " + isim + "!"

yaslar = {"Elif": 12, "Can": 11}
yaslar["Ece"] = 13

for isim, yas in yaslar.items():
    print(selamla(isim), yas, "yaşındasın.")
```

### Sık yapılan hatalar

| Hata | Neden olur? | Çözüm |
| --- | --- | --- |
| `KeyError: 'tost'` | Sözlükte olmayan bir anahtar istenmiş | Önce `in` ile kontrol et |
| `SyntaxError: ':' expected after dictionary key` | Anahtarın değeri yazılmamış | Her anahtardan sonra `:` ve değer yaz |
| `TypeError: kare() missing 1 required positional argument: 'sayi'` | Fonksiyon parantez boş çağrılmış | Değeri parantezin içine yaz: `kare(5)` |
| Ekranda `None` yazıyor | Fonksiyonda `return` unutulmuş | Sonucu `return` ile geri gönder |

## Haftanın ödevi

### ⭐ Soru 1 · Kantin fiyat listesi

Kantindeki 4 ürünü ve fiyatını bir sözlükte sakla. Sonraki satırlarda sözlüğe **yeni bir ürün ekle**. Bütün ürünleri fiyatlarıyla alt alta, en sonda da ürün sayısını yazdır.

**İpucu** 💡 `kantin["meyve"] = 30` yeni ürün ekler. Listelemek için `for urun, fiyat in kantin.items():`, saymak için `len(kantin)` kullan.

**Kontrol** · 4 ürünle başlayıp 1 ürün eklediğinde ekranda 5 ürün satırı ve `Ürün sayısı: 5` görünmeli.

Dosya: `soru1_kantin_fiyat_listesi.py`

### ⭐⭐ Soru 2 · Kare ve küp fonksiyonları

`kare(sayi)` ve `kup(sayi)` fonksiyonlarını `return` ile yaz. 1'den 5'e kadar her sayının karesini ve küpünü yazdır.

**İpucu** 💡 Küp, sayının kendisiyle üç kez çarpımıdır: 2 x 2 x 2 = 8. Fonksiyonların içinde `print` değil `return` kullan, yazdırma işini `for` döngüsünde yap.

**Kontrol** · 3 için kare 9, küp 27; 5 için kare 25, küp 125 çıkmalı.

Dosya: `soru2_kare_ve_kup.py`

### ⭐⭐⭐ Soru 3 · Kantin siparişi

`tutar(fiyat, adet)` adında, ödenecek parayı `return` ile döndüren bir fonksiyon yaz. İlk sorudaki sözlüğü bu dosyaya da ekle. Kullanıcıya ne istediğini sor. Ürün kantinde varsa kaç tane istediğini de sor ve toplam tutarı yazdır, yoksa `Bu ürün kantinde yok.` yazdır.

**İpucu** 💡 Bir fonksiyon iki parametre alabilir, aralarına virgül koyarız. Ürünü önce `if urun in kantin:` ile kontrol et, fiyatına `kantin[urun]` ile ulaş.

**Kontrol** · Tostun fiyatı 60 ise 3 tost için toplam 180 TL çıkmalı. Sözlükte olmayan bir ürün yazınca program hata vermemeli. Ürün adlarını küçük harfle yaz.

Dosya: `soru3_kantin_siparisi.py`

### ⭐⭐⭐ Soru 4 · Stok durumu

Stok listesini kullanıcının girdiği bir program yaz. `while` ile ürün adını ve adedini iste, bunları bir **sözlükte** sakla, "bitti" yazılınca dur. Aynı ürün yeniden girilirse listeye ikinci kez eklenmesin, **adedi artsın**. En sonda stokların **güncel durumunu** alt alta göster: adedi 0 olan ürün için `tükendi!`, diğerleri için adedini yazdır.

**İpuçları** 💡

- Boş bir sözlükle başla: `stok = {}`
- `while True:` döngüsünde önce ürün adını iste. "bitti" yazıldıysa adedi sormadan `break` ile çık.
- Adedi sayıya çevir: `adet = int(input("Adet: "))`
- Ürün daha önce girilmiş mi diye bak: `if urun in stok:`
- Girilmişse adedini artır: `stok[urun] = stok[urun] + adet`
- Girilmemişse `else` bölümünde yeni ürün olarak ekle: `stok[urun] = adet`
- Döngü bitince `for urun, adet in stok.items():` ile stokları gez, `if adet == 0:` ile tükenenleri ayır.
- Sonuç beklediğin gibi değilse araya `print(stok)` yaz ve sözlüğün içine bak.

**Kontrol** · Sırayla kalem 12, defter 0, silgi 7, kalem 8 ve bitti girdiğinde ekranda 3 ürün görünmeli: kalem 20 adet, defter tükendi, silgi 7 adet.

Dosya: `soru4_stok_durumu.py`

## Nasıl çalışacaksın?

1. Soruları önce `ilk-cozum` klasöründeki dosyalarda çöz ve VS Code'da çalıştır.
2. Sonra her soruyu **kopyalamadan**, kendin yeniden yazarak 5 kez tekrar et: `tekrar-1` … `tekrar-5` klasörleri.
3. Bitirince `TESLIM.md` dosyasını doldur ve `hafta-04` klasörünün tamamını kendi depona yükle.

Bu hafta toplam 24 Python dosyası yazacaksın (4 soru × 6).

Teslim adımları ana sayfadaki [Ödevini nasıl teslim edeceksin?](../README.md#ödevini-nasıl-teslim-edeceksin) bölümünde.
