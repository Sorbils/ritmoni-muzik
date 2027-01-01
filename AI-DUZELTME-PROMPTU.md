# Ritmoni v0.9.6 — Başka Yapay Zeka İçin Hazır Düzeltme Promptu

Aşağıdaki bloğu **Ritmoni Android kaynak kodlarının bulunduğu** yapay zeka oturumuna doğrudan kopyalayıp yapıştırabilirsin:

---

```markdown
Ritmoni Android projemde (`com.sescep.app`, `v0.9.6`, `versionCode 17`, `minSdk 26`, `targetSdk 36`, Kotlin + Jetpack Compose + Media3) statik APK incelemesinden çıkan aşağıdaki bulguları kaynak kodda tek tek kontrol edip uygula. Her değişiklikten önce ilgili dosyayı oku, gerçekten mevcutsa ve güvenliyse uygula, sonunda `./gradlew assembleRelease` (veya mevcut test/lint görevlerini) çalıştırıp özet ver.

### 1. Öncelik: Release küçültme ve debug sızıntı kontrolü
- `app/build.gradle(.kts)` içinde `buildTypes.release` altında `isMinifyEnabled = true` ve `isShrinkResources = true` ayarlarını kontrol et ve etkinleştir (eksik `proguard-rules.pro` kuralları varsa Media3, Coil, OkHttp, Glance, serialization/reflection sınıflarını bozmadan ekle).
- `androidx.compose.ui:ui-test-manifest` bağımlılığının yalnızca `debugImplementation` altında olduğundan emin ol (debug APK'da `androidx.activity.ComponentActivity` `exported="true"` görünüyor; release manifest'te dışa açık kalmamalı).

### 2. Öncelik: `User-Agent` tutarsızlıklarını merkezileştir
- Projede zaten `com.sescep.app.network.SesCepUserAgent` var, ancak kodda şu sabit dizeler dağınık hâlde bulundu:
  - `Ritmoni/0.9 (personal)` (lyrics / LrcLib civarı)
  - `Ritmoni/0.9 (Android personal music app)` (playback / artwork)
  - `Ritmoni/0.9 (Android personal music app; non-commercial)` (network / provider)
  - `Ritmoni/0.9 (Android personal music app; https://github.com/sescep)` (artwork / cover lookup)
  - `Ritmoni/0.9.6` (update / audio)
- Tüm bu yerleri `SesCepUserAgent` üzerinden dinamik `BuildConfig.VERSION_NAME` ve güncel repo URL'si (`https://github.com/Sorbils/ritmoni-muzik` veya doğru depo adresi) kullanacak şekilde tek noktada birleştir.

### 3. Öncelik: Bağımlılık temizliği ve güncelleme
- `androidx.security:security-crypto:1.1.0-alpha06` için projede `EncryptedSharedPreferences`, `MasterKey` veya `androidx.security.crypto` araması yap. Hiçbir yerde kullanılmıyorsa bağımlılıktan kaldır (APK'nın `com.sescep.*` sınıflarında referans görülmedi).
- `androidx.work:work-runtime-ktx:2.7.1` sürümünü Android 14–16 uyumlu güncel stabil sürüme (`2.9+` / `2.10+`) yükselt (bu aynı zamanda eski `room-runtime:2.2.5` geçişli bağımlılığını da günceller). Gerekirse Worker/Notification uyumluluklarını kontrol et.

### 4. Öncelik: `assets/audio/ritim-test.mp3` kontrolü (481 KB)
- Kodda `"ritim-test.mp3"` referansı var (`data/` paketi). Kullanım yerini incele:
  - Yalnızca geliştirme/test amaçlıysa referansı kaldırıp dosyayı `app/src/debug/assets/audio/` altına taşı.
  - Bilerek eklenmiş örnek/demo şarkıysa yerinde bırak ve neden tutulduğunu not et.

### 5. Öncelik: Güvenlik sertleştirme kontrolü (bozmadan)
- `UpdateManifestLogic` / `UpdateChecker`: SHA-256 doğrulaması (`verifyFileSha256`) zaten var. Manifest ve APK indirme URL'lerinin yalnızca `https://` olmasını zorunlu kıldığını doğrula; mümkünse yükleme öncesi APK imza sertifikasını da doğrula.
- `WifiTransferServer` / `WifiTransferPolicy`: Cihaz onay akışı (`approveDevice` / `denyDevice`), `isPrivateIpv4` ve `MAX_UPLOAD_BYTES` zaten mevcut. Dosya adında path traversal (`../`), büyük header/body DoS ve onaylanmamış cihazların endpoint erişimi olmadığını doğrula.

### 6. Öncelik: Google Play hazırlığı (planlanıyorsa)
- `READ_MEDIA_VIDEO` şu an `Mp4AudioExtractor` (`video/mp4`, `video/x-m4v`) için kullanılıyor. Eğer Play Store hedefleniyorsa geniş `READ_MEDIA_VIDEO` izni yerine sistem `ACTION_OPEN_DOCUMENT` / Photo Picker ile video seçmeye geçiş planını çıkar.
- `REQUEST_INSTALL_PACKAGES`, `WRITE_SETTINGS`, `READ_CONTACTS`/`WRITE_CONTACTS`, `SCHEDULE_EXACT_ALARM`, `USE_FULL_SCREEN_INTENT` izinleri için flavor/politika notu oluştur.

### 7. Öncelik: Çıktı
- Değiştirdiğin dosyaların özetini (diff), kaldırdığın/güncellediğin bağımlılıkları ve release APK boyutunun önceki 24 MB debug boyutuna göre ne kadar düştüğünü raporla.
- Değişiklikleri mümkünse ayrı bir branch'te tut ve mevcut `catalog.json` uyumluluğunu bozma.
```

---

## İsteğe Bağlı: `catalog.json` (`Sorbils/ritmoni-muzik`) İyileştirme Promptu

```markdown
`catalog.json` dosyasındaki 186 şarkıda tekrarlanan id/başlık veya bozuk URL yok; ancak:
- `pop-000` ("Her Anın Ritmi"), `rap-000` ("Sokak Lambası") ve `turku-000` ("Dağlar Yol Verir") şarkılarında `lyrics` ve `bpm` alanları eksik.
- 97 şarkıda `mood` alanı boş (`Dertli Rap`: 38, `Türkü`: 28, `Duygusal Pop`: 16, `Arabesk`: 7, `Arabesk Rap`: 3, `Hip-hop`: 3, `Pop`: 1, `Rap`: 1).
Mevcut şemayı, `id`'leri ve `songs-v1` URL'lerini bozmadan bu eksik meta verileri doldur ve JSON doğrulaması yap.
```
