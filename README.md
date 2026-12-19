# saintfetch

c# ile yazılmış küçük bir terminal fetch aracı. android (termux) ve linux için.

## gösterdikleri

- kullanıcı, os, kernel, mimari
- çekirdek sayısı, root yetkisi
- kabuk, açık kalma süresi, .net sürümü
- android'de ayrıca: işlemci, su dosyası, logcat durumu

## çalıştırma

.net 11 sdk gerekir.

```bash
dotnet run
```

## linux için paketleme

çıkan dosyayı kullananın .net kurmasına gerek yok.

```bash
dotnet publish -c Release -r linux-x64 -o out/linux
./out/linux/saintfetch
```

arm işlemcili linux için `linux-arm64` kullan.

## logo değiştirme

ilk çalıştırmada `~/.config/saintfetch/logo.txt` oluşur. bu dosyayı düzenleyerek logoyu değiştirebilirsin.
