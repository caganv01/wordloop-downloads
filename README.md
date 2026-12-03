<div align="center">

# WordLoop

**Metni seç. Çevir. Kaydet. Kendi kelimelerinle tekrar yap.**

Windows'ta çalışırken karşılaştığın kelimeleri çevir, hesabına kaydet ve telefonunda aynı hesapla tekrar et.

[![Windows için indir — 64 bit kurulum dosyası](assets/windows-download.svg)](https://github.com/caganv01/wordloop-downloads/releases/latest/download/WordLoop-win-Setup.exe)

[![Android için indir — telefon kurulum dosyası](assets/android-download.svg)](https://github.com/caganv01/wordloop-downloads/releases/latest/download/WordLoop-Android.apk)

**Windows ve Android · Ücretsiz · Test sürümü**

[İndirme başlamadı mı? Sürüm sayfasını aç →](https://github.com/caganv01/wordloop-downloads/releases/latest)

</div>

---

## 1. İndir ve kur

### Bilgisayar: Windows

1. Yukarıdaki **Windows için indir** düğmesine bas. GitHub hesabına giriş yapman gerekmez.
2. İndirilen **WordLoop-win-Setup.exe** dosyasını aç.
3. Kurulum tamamlandığında WordLoop açılır. Sonraki açılışlarda masaüstündeki veya Başlat menüsündeki **WordLoop** kısayolunu kullan.

Ek bir .NET kurulumu ya da tarayıcı eklentisi gerekmez. Giriş, çeviri ve cihazlar arasında eşitleme için internet bağlantısı gerekir.

> Sürüm sayfasından indiriyorsan **Assets** bölümündeki **WordLoop-win-Setup.exe** dosyasını seç. Windows kurulumu için **Source code**, **.nupkg** veya **.json** dosyalarını indirmen gerekmez.

### Telefon: Android

1. Bu sayfayı telefonundaki tarayıcıdan aç ve yeşil **Android için indir** düğmesine dokun.
2. İndirilen **WordLoop-Android.apk** dosyasını aç. İstersen tarayıcının **İndirilenler** bölümünden bulabilirsin.
3. Telefonun bu tarayıcıdan uygulama kurmak için izin sorarsa Android'in gösterdiği izni inceleyip onayla; ardından **Yükle**'ye dokun. Menü adı telefonuna ve Android sürümüne göre değişebilir.
4. Kurulum bitince **Aç**'a dokun ve bilgisayardaki hesabınla giriş yap.

**Android 7 ve üzeri, 64 bit ARM telefonlar içindir.** İş veya okul telefonunda kurulum engelliyse cihaz yöneticine danış. **iPhone sürümü henüz yok.**

> **Android indirme uyarısı**  
> WordLoop, GitHub üzerinden APK olarak dağıtılıyor. Tarayıcın indirmeden önce uyarı gösterebilir veya Android ilk kurulumda tarayıcıya uygulama yükleme izni sorabilir. APK'yı bu sayfadaki resmi bağlantıdan indir ve Google Play Protect'i açık tut. Play Protect dosyayı zararlı olarak işaretlerse kurulumu durdur. [Google Play Protect hakkında](https://support.google.com/android/answer/2812853?hl=tr)

<details>
<summary><strong>APK'nın dosya özetini ve imzasını nasıl doğrularım?</strong></summary>

İndirdiğin sürümün **Assets** bölümündeki `SHA256SUMS.txt` dosyasını aç. Windows'ta APK ile aynı klasörde PowerShell açıp şu komutu çalıştır. Çıkan değerin `WordLoop-Android.apk` satırıyla eşleşmesi gerekir.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\WordLoop-Android.apk
```

Android SDK Build Tools ile APK'nın imzasını kontrol edebilirsin.

```text
apksigner verify --print-certs WordLoop-Android.apk
```

WordLoop yayın sertifikasının SHA-256 parmak izi:

```text
db07bfa1ff6e048815ef92a6aeb547ff3f69ac557c8eb971a5d07156a8cbd6a7
```

Dosya özeti indirdiğin kopyanın yayımlanan dosyayla aynı olduğunu, imza ve parmak izi de dosyanın WordLoop yayın anahtarıyla imzalandığını doğrular. Bu kontroller uygulamanın davranışı hakkında güvenlik garantisi vermez. [APK imzasını doğrulama](https://developer.android.com/tools/apksigner)

</details>

Sürüm sayfasından indiriyorsan telefon için **WordLoop-Android.apk**, bilgisayar için **WordLoop-win-Setup.exe** seç.

## 2. Hesabına giriş yap

- **İlk kez kullanıyorsan:** **Hesap oluştur** bölümünden kullanıcı adı ve şifre belirle. E-posta adresi istenmez.
- **Daha önce hesap açtıysan:** **Giriş yap** bölümünde aynı kullanıcı adı ve şifreyi kullan. Her cihaz için yeni hesap oluşturma.
- **Beni hatırla:** İşaretlersen oturumun sonraki açılışta hatırlanır. İşaretlemezsen programı tamamen kapatıp açtığında yeniden giriş yaparsın.

Kullanıcı adı 3–24 karakterden oluşur: küçük harf, rakam veya alt çizgi. Örnek: **ahmet_01**. Şifre en az **8 karakter** olmalıdır. Kullanıcı adın zaten alınmışsa farklı bir ad seç; hesap sana aitse **Giriş yap** bölümünü kullan.

## 3. İlk kelimeni kaydet

1. Hesabına giriş yap ve ana ekranda **Çeviri açık** olduğunu kontrol et.
2. Firefox gibi bir tarayıcıda normal bir sayfa aç. Bir kelimeye çift tıkla veya metni fareyle sürükleyerek seç.
3. Seçimin yanında çıkan **Çevir** düğmesine bas.
4. Çeviriyi gördüğünde **Kaydet** düğmesine bas.

Kaydettiğin kelimeler **Bugün** ve **Paketler** bölümlerinde görünür. İlk kelime hemen **Paket 1**'e eklenir; 20 kelimenin dolmasını beklemen gerekmez. Kelimeler 20'lik paketler halinde düzenlenir. **+ Kelime ekle** ile kendin de ekleyebilir, istemediğin kelimeleri **Sil** ile kaldırabilirsin.

Varsayılan çeviri, metnin dilini otomatik algılar ve Türkçeye çevirir. Çeviri kartının üstündeki dil adlarına tıklayarak Türkçe, İngilizce, Almanca ve Korece arasında yön seçebilirsin.

## Telefonda nasıl devam ederim?

Android uygulamasında **Giriş yap** bölümünü açıp bilgisayardaki kullanıcı adı ve şifreni kullan. Kaydettiğin kelimeler aynı hesaptan gelir; paketler üzerinden quiz çözebilirsin.

Telefonda yeniden hesap oluşturma. Mevcut kullanıcı adı ve şifreni **Giriş yap** bölümüne yazman yeterlidir.

## Güncellemeler nasıl gelir?

### Windows

**Ayarlar → Güncellemeleri otomatik kontrol et** açıkken uygulama günde en fazla bir kez yeni sürüme bakar. Bu tercihi değiştirince **Kaydet**'e bas.

İstediğin zaman **Ayarlar → Güncellemeleri denetle** ile kendin de kontrol edebilirsin. Yeni sürüm varsa **İndir ve güncelle** düğmesine basıp onay verirsin. Güncelleme tamamlanınca WordLoop yeniden açılır.

**Sen başlatmadan güncelleme indirilmez veya kurulmaz.** Daha önce indirdiğin bir güncelleme de sonraki açılışta kendiliğinden kurulmaz. Hesabın ve kaydettiğin kelimeler korunur.

### Android

**Ayarlar → Güncellemeleri denetle** ile yeni sürüme bakabilirsin. Yeni sürüm varsa indirme düğmesi tarayıcıyı açar. İndirdiğin APK'yı açıp kurulumu Android'de onayla. **Android için indir** düğmesiyle de güncel APK'ya ulaşabilirsin.

Eski deneme APK'sı kuruluysa aşağıdaki açıklamayı kontrol et.

## Kısa yardım

<details>
<summary><strong>Çevir düğmesi görünmüyor.</strong></summary>

Önce hesabına giriş yaptığını ve **Çeviri açık** olduğunu kontrol et. **Ayarlar → Çevirinin kapalı olduğu programlar** listesinde kullandığın program varsa çeviriyi yeniden aç.

Normal bir web sayfasındaki metni seçerek dene. Resmin içindeki yazılar, tarayıcının bazı özel sayfaları ve metin seçimini uygulamaya sunmayan programlarda düğme çıkmayabilir.

</details>

<details>
<summary><strong>Pencereyi kapattım, program çalışmaya devam ediyor.</strong></summary>

Pencereyi kapatınca WordLoop, saatin yanındaki simgeler bölümünde çalışmaya devam eder. Simge gizliyse yukarı okunu aç. WordLoop simgesine tıklayarak pencereyi tekrar açabilirsin.

Tamamen kapatmak için simgeye sağ tıkla ve **Programı kapat** seçeneğini seç.

</details>

<details>
<summary><strong>Windows kurulum sırasında uyarı gösteriyor.</strong></summary>

Bu test sürümünün kurulum dosyası henüz kod imzalı değildir; Windows yayıncı veya uygulama itibarı uyarısı gösterebilir. Dosyayı bu sayfadaki resmi indirme bağlantısından aldığını kontrol et. **Windows Defender'ı kapatma.** İş bilgisayarın kurulumu engelliyorsa iş yerinin BT sorumlusuna danış.

</details>

<details>
<summary><strong>Telefonda eski deneme sürümü var; yeni APK yüklenmiyor.</strong></summary>

İlk deneme APK'sı farklı bir geliştirme anahtarı kullanıyordu. Android, yeni yayın sürümünü bu deneme sürümünün üzerine kurmayı kabul etmeyebilir. **Kayıtlarının hesabına eşitlendiğini kontrol etmeden eski uygulamayı kaldırma.** Geçiş için uygulamanın yöneticisiyle görüş; kayıtlı hesabını yeniden oluşturman gerekmez.

</details>

<details>
<summary><strong>Eski ZIP sürümünü kullanıyorum.</strong></summary>

Saatin yanındaki WordLoop simgesine sağ tıklayıp **Programı kapat** seçeneğini seç. Bu sayfadaki kurulum dosyasını bir kez çalıştır. Sonrasında yeni WordLoop kısayolunu kullan. Hesabını yeniden oluşturman gerekmez.

</details>

## Hesabında hangi bilgiler tutulur?

**Çevir** düğmesine bastığında seçtiğin metin çeviri hizmetine gönderilir. **Kaydet** dediğin kelimeler, metinler ve çevirileri hesabında tutulur; uygulamanın yöneticisi kaydettiğin içerikleri görebilir.

---

Bu depo WordLoop'un kurulum ve güncelleme dosyalarını dağıtmak içindir. **Mevcut sürüm test aşamasındadır.**
