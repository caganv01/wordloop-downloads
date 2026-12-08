# WordLoop APK verification

Download **WordLoop-Android.apk** and **SHA256SUMS.txt** from the same release on the [official WordLoop release page](https://github.com/caganv01/wordloop-downloads/releases/latest).

## File hash

Open PowerShell in the directory containing the APK and run the following command. The result should match the `WordLoop-Android.apk` entry in `SHA256SUMS.txt`.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\WordLoop-Android.apk
```

## Release signature

Use Android SDK Build Tools to verify the APK signature.

```text
apksigner verify --print-certs WordLoop-Android.apk
```

Compare the signing certificate's SHA-256 fingerprint with this value:

```text
db07bfa1ff6e048815ef92a6aeb547ff3f69ac557c8eb971a5d07156a8cbd6a7
```

The file hash shows whether your downloaded copy matches the published APK. The signature and fingerprint verify that the APK was signed with the WordLoop release key. [Android signature verification tool](https://developer.android.com/tools/apksigner)
