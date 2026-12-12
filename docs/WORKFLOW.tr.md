# NextMessage · Yetkili taslak ve gönderim

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Modül sayfası](../README.tr.md)

Önerilen iş akışı. Bu depo belge aşamasındadır; çalışan hizmeti, otomasyonu veya üretim dağıtımını doğrulamaz.

![Yetkili taslak ve gönderim](../assets/workflow.tr.svg)

## Adımlar

1. Yetkili konuşmayı, alıcı kitlesini, göndericiyi ve amacı doğrula. Mevcut mesajı okuma yetkisi, onu yeniden kullanma veya gönderme yetkisi değildir.
2. Yalnızca amaç için gerekli bilgiyi kullan. Taslağı gönderimden ayrı tut; özel yazışmayı izinsiz yeni alıcıya veya sağlayıcıya verme.
3. Göndermeden önce tam taslak sürümünü, alıcıları ve eylemi verilen yetkiyle eşleştir. Kapsam değiştiğinde eski onayı yeniden kullanma.
4. Yetki varsa yetkiyle eşleşen taslağı bir kez gönder. Sonuç belirsizse tekrar göndermeden önce teslim durumunu kontrol et.
5. Durumu dürüstçe göster: taslak, teslim için kabul edildi, varsa teslim doğrulandı, başarısız veya belirsiz. Teslim, rıza değildir.

## Durma koşulu

Gönderici veya alıcı yetkisi eksikse, kitle değişmişse ya da taslak eşleşmiyorsa gönderme.

## Önerilen kabul kontrolleri

- Taslağın hazırlanması tek başına gönderim yapmaz.
- Alıcı kitlesi değişince eski yetki kullanılamaz.
- Belirsiz gönderim tamamlanmış sayılmaz ve otomatik yinelenmez.

İncelenen kaynak: [`main` README](https://github.com/human-centered-computing/nextmessage/blob/28f20474131d5cf7873a3c0f1bd2f44075edc5ed/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextMessage).
