# Hafta 02 · Karar Veren Programlar

Büyükçekmece BİLSEM · Yapay Zekâ Atölyesi

**Son teslim tarihi: 7 Ocak 2027 Perşembe**

**Ders sunumu:** [Karar Veren Programlar (PDF)](sunum-karar-veren-programlar.pdf)

## Bu hafta neler öğrendik?

- **Karşılaştırmalar** `True` (doğru) ya da `False` (yanlış) sonucu verir: `==  !=  <  >  <=  >=`
- Dikkat: `=` kutuya değer koyar, `==` karşılaştırır.
- `if` koşul doğruysa, `else` yanlışsa çalışır. `elif` ek seçenekler ekler. Koşullar yukarıdan aşağı kontrol edilir ve ilk doğru olanın bloğu çalışır.
- `if`, `elif` ve `else` satırları iki nokta `:` ile biter. Koşula bağlı satırlar 4 boşluk **girinti** ile yazılır.
- `and` iki koşul da doğruysa, `or` en az biri doğruysa `True` verir. `not` sonucu tersine çevirir.
- Kurallarla karar veren programlara **uzman sistem** denir. Kararının nedenini açıklayabilir ama bütün kuralları insanların yazması gerekir.

```python
sicaklik = int(input("Hava kaç derece? "))
yagmur = input("Yağmur yağıyor mu? (e/h) ")

if yagmur == "e" and sicaklik < 15:
    print("Mont giy ve şemsiye al!")
elif yagmur == "e":
    print("Şemsiyeni unutma!")
elif sicaklik < 15:
    print("Mont giy, hava soğuk.")
else:
    print("Harika bir gün, keyfini çıkar!")
```

### Sık yapılan hatalar

| Hata | Neden olur? | Çözüm |
| --- | --- | --- |
| `SyntaxError: expected ':'` | `if` satırının sonunda `:` yok | Satır sonuna `:` ekle |
| `IndentationError: expected an indented block` | `if` altındaki satır girintisiz | Satır başına 4 boşluk koy |
| `SyntaxError: invalid syntax. Maybe you meant '=='...` | Karşılaştırmada tek `=` kullanılmış | `==` yaz |

## Haftanın ödevi

### ⭐ Soru 1 · Akıllı termostat

Kullanıcıdan oda sıcaklığını al. 18'in altındaysa "Isıtıcı açıldı", 26'nın üstündeyse "Klima açıldı", ikisinin arasındaysa "Sıcaklık ideal" yazdır.

**İpucu** 💡 `if`, `elif`, `else` kullan: önce `< 18`, sonra `> 26` kontrol et.

**Kontrol** · 15 → ısıtıcı, 30 → klima, 22 → ideal. Sınır değerleri de dene: 18 ve 26 ideal olmalı.

Dosya: `soru1_akilli_termostat.py`

### ⭐⭐ Soru 2 · Şifre kontrolü

Programın içinde bir şifre belirle. Kullanıcının girdiği şifre doğruysa "Giriş başarılı", yanlışsa "Hatalı şifre" yazdır.

**İpucu** 💡 `sifre = "zeki123"` yaz, girilen şifreyi `==` ile karşılaştır.

**Kontrol** · Doğru şifreyle bir kez, yanlış şifreyle bir kez dene. Büyük-küçük harf farkının sonucu değiştirdiğini gör.

Dosya: `soru2_sifre_kontrolu.py`

### ⭐⭐⭐ Soru 3 · Spor danışmanı (mini uzman sistem)

Kullanıcıya iki evet/hayır sorusu sor (örneğin "Takım sporlarını sever misin?" ve "Açık havada olmayı sever misin?"). `and` kullanarak dört farklı spor önerisi veren bir danışman yaz.

**İpucu** 💡 Cevapları `e` ya da `h` olarak al. Dört durum: `e` ve `e`, `e` ve `h`, `h` ve `e`, `h` ve `h`.

**Kontrol** · Dört cevap birleşimini de dene. Her birinde farklı bir spor önerilmeli.

Dosya: `soru3_spor_danismani.py`

## Nasıl çalışacaksın?

1. Soruları önce `ilk-cozum` klasöründeki dosyalarda çöz ve VS Code'da çalıştır.
2. Sonra her soruyu **kopyalamadan**, kendin yeniden yazarak 5 kez tekrar et: `tekrar-1` … `tekrar-5` klasörleri.
3. Bitirince `TESLIM.md` dosyasını doldur ve `hafta-02` klasörünün tamamını kendi depona yükle.

Bu hafta toplam 18 Python dosyası yazacaksın (3 soru × 6).

Teslim adımları ana sayfadaki [Ödevini nasıl teslim edeceksin?](../README.md#ödevini-nasıl-teslim-edeceksin) bölümünde.
