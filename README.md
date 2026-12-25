# Köz (Otel Finans ve Maliyet) — güncelleme kaynağı

Bu depo yalnız programın ekran dosyalarını taşır (`app/`). Kurulu bilgisayarlar açılışta
`app/surum.txt` dosyasına bakar; sürüm değiştiyse `app/dosyalar.txt` listesindeki dosyaları
indirir ve SHA-256 ile doğrular.

Bu depoda veri, şifre, gizli anahtar veya SQL yoktur. Ana kaynak kod özel depodadır.

Yeni sürüm yayınlarken `app` klasörünün tamamı birlikte yüklenir (surum.txt, dosyalar.txt ve değişen dosyalar aynı commit'te).
