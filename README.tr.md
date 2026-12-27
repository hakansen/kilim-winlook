# kilim-winlook

[English](README.md) · **Türkçe**

[iyi](https://iyi.dev) dilinin arayüz kütüphanesi [kilim](https://github.com/Tuntii/kilim) için, pencereyi Windows'un kendi programlarına benzeten bileşenler: Segoe UI 9 pt, kullanıcının vurgu rengi, açık ve koyu mod. Gruplu tablo ve tepsi simgesi de var. Yalnızca Windows içindir.

kilim'in resmî bir parçası değildir; kilim Windows'ta bu paket olmadan da çalışır.

| Açık | Koyu |
|---|---|
| ![Galeri, açık](docs/light.png) | ![Galeri, koyu](docs/dark.png) |

Bunlarla yapılmış bir program: [iyi ile Port Killer](https://github.com/hakansen/port-killer-iyi).

## Kullanım

Projende, iyi 0.22.0 ile:

```powershell
iyi get github.com/hakansen/kilim-winlook
iyi get github.com/tuntii/kilim
```

Yazı tipi pencereden önce, görünüm pencereden sonra verilir. Örnek kod ve modül listesi [İngilizce README](README.md#use)'de. Bileşenlerin hepsini görmek için bu klasörde `iyi run gallery.iyi` çalıştır.

Maskeli alan ve tutar kalıpları kilim'in kendi alanıdır; buradaki `input` ve `money_input` ona etiket, hata mesajı ve kur listesi ekler. Pencere ikonu, üstte kalma ve görev çubuğu düğmesi de kilim'dedir: `win.icon`, `win.on_top`, `taskbar: false`.

## Sınırlar

- Ekran okuyucu tablonun başlıklarını okur, satırlarını okumaz.
- Tabloda sütun genişliği fareyle değişmez, aynı anda tek satır seçilir.
- Metinler Türkçe sıraya göre sıralanır.
- Yazıyı 9 pt yapmak için pencere kilim'in ölçeğinin 0,8'iyle çizilir; kendi stil kurallarındaki ölçüler de o oranda küçülür.
- Yalnızca Windows 10'da denendi.

## Teşekkürler

[kilim](https://github.com/Tuntii/kilim): Tuntii. [iyi](https://github.com/iyilang/iyi): Serdar Doğruyol ve katkıda bulunanlar. İkisi de Apache-2.0.

## Lisans

[MIT](LICENSE)
