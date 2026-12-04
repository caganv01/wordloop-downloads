# WordLoop APK doğrulama

WordLoop’un [resmî sürüm sayfasından](https://github.com/caganv01/wordloop-downloads/releases/latest) **WordLoop-Android.apk** ve aynı sürümün **SHA256SUMS.txt** dosyasını indir.

## Dosya özeti

APK’nın bulunduğu klasörde PowerShell aç ve şu komutu çalıştır. Çıkan değer `SHA256SUMS.txt` dosyasındaki `WordLoop-Android.apk` satırıyla eşleşmeli.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\WordLoop-Android.apk
```

## Yayın imzası

Android SDK Build Tools ile APK imzasını doğrulayabilirsin.

```text
apksigner verify --print-certs WordLoop-Android.apk
```

Sertifikanın SHA-256 parmak izini aşağıdaki değerle karşılaştır.

```text
db07bfa1ff6e048815ef92a6aeb547ff3f69ac557c8eb971a5d07156a8cbd6a7
```

Dosya özeti indirilen kopyanın yayımlanan APK ile aynı olduğunu gösterir. İmza ve parmak izi APK’nın WordLoop yayın anahtarıyla imzalandığını doğrular. [Android imza doğrulama aracı](https://developer.android.com/tools/apksigner)
