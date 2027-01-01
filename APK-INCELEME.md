# Ritmoni v0.9.6 (Debug) — APK İnceleme ve Yayın Öncesi Kontrol Listesi

> Bu rapor, derlenmiş `ritmoni-v0.9.6-debug.apk` paketinin statik incelemesi (manifest, paket yapısı, bağımlılık sürümleri, izinler, boyut dağılımı ve sabit uç noktalar) sonucunda hazırlanmıştır. Kaynak kod deposu erişilebilir olmadığı için kod içi mantık analizi içermez.

## 1. Genel Bilgiler

| Alan | Değer |
| --- | --- |
| Uygulama / Paket adı | Ritmoni (`com.sescep.app`) |
| Sürüm (`versionName` / `versionCode`) | `0.9.6` / `17` |
| Derleme tipi | `debug` (`debuggable="true"`) |
| `minSdkVersion` | `26` (Android 8.0) |
| `targetSdkVersion` / `compileSdkVersion` | `36` (Android 16) |
| Dosya boyutu | ~24,0 MB (sıkıştırılmamış ~71,9 MB) |
| SHA-256 | `d7cff6ff031222224a7f39bc0be1346c2c339d8fe8a342de2907bffde41c4fb5` |

## 2. Boyut Dağılımı

| Bileşen | Sıkıştırılmış | Sıkıştırılmamış |
| --- | ---: | ---: |
| `*.dex` (14 dosya) | 21,92 MB | 69,48 MB |
| `resources.arsc` | 0,76 MB | 0,76 MB |
| `res/` | 0,50 MB | 1,05 MB |
| `assets/` | 0,46 MB | 0,48 MB |
| `okhttp3/` | 0,04 MB | 0,04 MB |
| `lib/` (`libandroidx.graphics.path.so`, 4 ABI) | 0,04 MB | 0,04 MB |
| Diğer (`kotlin/`, manifest, `META-INF/`) | ~0,01 MB | ~0,05 MB |

## 3. Mimari ve Öne Çıkan Özellikler

* **Dil / UI / Temel Kütüphaneler:** Kotlin, Jetpack Compose `1.7.6`, Material 3 `1.3.1`, Lifecycle `2.8.7`, Activity `1.9.3`, Core `1.15.0`, Glance AppWidget `1.1.1`, Media3, DataStore `1.0.0`, Palette `1.0.0`, SplashScreen `1.0.1`, OkHttp, Coil, Kotlin Coroutines `1.8.1`.
* **Modül Yapısı:** `com.sescep.app` altında **17 alt pakette 273 üst seviye sınıf** (`alarm`, `artwork`, `audio`, `backup`, `data`, `domain`, `lyrics`, `model`, `network`, `playback`, `provider`, `ringtone`, `tags`, `ui`, `update`, `visualizer`, `widget`).
* **Çalma ve Android Auto:** Media3 tabanlı `SesCepPlaybackService`, `automotive_app_desc.xml` (`uses name="media"`) ve `AutoBrowseTree`.
* **Ses Motoru:** Ekolayzır, çıkış cihazına özel EQ profili (`DeviceEqProfileRouter`), Crossfade, ReplayGain normalizasyon, nakarat algılama (`ChorusDetector`), dalga formu (`WaveformExtractor`), spektrum görselleştirici (`SpectrumAnalyzer`, `VisualizerHub`).
* **Çevrimiçi Katalog ve Zenginleştirme:**
  * `https://raw.githubusercontent.com/Sorbils/ritmoni-muzik/main/catalog.json`
  * Internet Archive (`archive.org`), ccMixter (`ccmixter.org`), Wikimedia Commons (`commons.wikimedia.org`)
  * Şarkı sözleri: LrcLib (`lrclib.net`)
  * Kapak bulma: iTunes Search, MusicBrainz, Cover Art Archive
* **Ek Araçlar:** Zil sesi kesici ve kişiye özel zil sesi, müzik alarmı, geri almalı etiket düzenleyici (`TagFixer` / `TagUndoStore`), Wi-Fi kablosuz müzik aktarımı (`WifiTransferServer`), yedekleme/geri yükleme (`RitmoniBackupManager`), uygulama içi güncelleme (`UpdateChecker`), 4×1 ve 4×2 Glance ana ekran widget'ları.

## 4. İzinler ve Güvenlik Özeti

### Olumlu Ayarlar
* `usesCleartextTraffic="false"`
* `network_security_config.xml`: `cleartextTrafficPermitted="false"` ve yalnızca `system` sertifikalarına güveniliyor.
* `allowBackup="false"`
* `READ_EXTERNAL_STORAGE` (`maxSdkVersion=32`) ve `WRITE_EXTERNAL_STORAGE` (`maxSdkVersion=28`) doğru şekilde sınırlandırılmış.
* Dışa açık uygulama bileşenleri yalnızca beklenenlerle sınırlı: `MainActivity`, `SesCepPlaybackService`, `SesCepWidget4x1Receiver` ve `SesCepWidget4x2Receiver`. (Debug derlemesinde ayrıca `ui-test-manifest` kaynaklı `androidx.activity.ComponentActivity` dışa açık görünüyor.)

### Dikkat Edilecek İzinler (Özellikle Google Play Dağıtımı İçin)
* `REQUEST_INSTALL_PACKAGES` (uygulama içi APK güncelleme için)
* `WRITE_SETTINGS` (zil sesi atama için)
* `READ_CONTACTS` / `WRITE_CONTACTS` (kişiye özel zil sesi için)
* `SCHEDULE_EXACT_ALARM` / `USE_FULL_SCREEN_INTENT` (müzik alarmı için)
* `READ_MEDIA_VIDEO` (video dosyalarından ses çıkarma için kullanılmıyorsa kaldırılabilir)

## 5. Yayın Öncesi Yapılacaklar (Aksiyon Listesi)

- [ ] **Release derlemesinde R8 ve kaynak küçültmeyi aç:** `buildTypes.release` içinde `isMinifyEnabled = true` ve `isShrinkResources = true` etkinleştirin (`*.dex` şu an 21,92 MB / açılmış 69,48 MB; `material-icons-extended` da ciddi yer kaplıyor).
- [ ] **Test ses dosyasını ayır:** `assets/audio/ritim-test.mp3` (481.160 bayt) yalnızca geliştirme/test amaçlıysa `app/src/debug/assets/audio/` altına taşıyın.
- [ ] **Debug test bağımlılığını kontrol et:** `androidx.compose.ui:ui-test-manifest` bağımlılığının yalnızca `debugImplementation` altında olduğundan emin olun (`ComponentActivity` release APK'da `exported="true"` kalmamalı).
- [ ] **Eski / alpha bağımlılıkları güncelle:**
  - `androidx.work:work-runtime-ktx` (`2.7.1` → `2.9+` / `2.10+`; beraberindeki eski `room-runtime:2.2.5` geçişli bağımlılığını da günceller).
  - `androidx.security:security-crypto` (`1.1.0-alpha06` alpha sürüm; güncel stabil alternatife geçin).
- [ ] **User-Agent ve repo bağlantısını güncelle:** `Ritmoni/0.9 (Android personal music app; https://github.com/sescep)` sabit metnini dinamik sürüm (`BuildConfig.VERSION_NAME` → `0.9.6`) ve güncel depo URL'siyle eşitleyin.
- [ ] **Google Play dağıtımı planlanıyorsa izinleri gözden geçir:** `REQUEST_INSTALL_PACKAGES`, `USE_FULL_SCREEN_INTENT` ve `READ_MEDIA_VIDEO` için politika uyumluluğunu doğrulayın.
- [ ] **Release imzalama:** Bu sürüm `debug` imzalıdır; son kullanıcı dağıtımı için release keystore ile imzalanmış `release` APK/AAB üretin.
