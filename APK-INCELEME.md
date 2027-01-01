# Ritmoni v0.9.6 (Debug) — Kapsamlı Teknik İnceleme ve Katalog Denetimi

> Bu rapor, `ritmoni-v0.9.6-debug.apk` paketinin 2 turlu statik incelemesi ve `Sorbils/ritmoni-muzik` üzerindeki `catalog.json` (186 şarkı) denetimi sonucunda hazırlanmıştır. Kaynak kod deposu erişilebilir olmadığı için Kotlin/Gradle içi satır bazlı mantık analizi içermez; tüm düzeltmeler için hazır AI görev promptu [`AI-DUZELTME-PROMPTU.md`](AI-DUZELTME-PROMPTU.md) dosyasındadır.

## 1. Genel Bilgiler

| Alan | Değer |
| --- | --- |
| Uygulama / Paket adı | Ritmoni (`com.sescep.app`) |
| Sürüm (`versionName` / `versionCode`) | `0.9.6` / `17` |
| Derleme tipi | `debug` (`debuggable="true"`, D8 `8.9.32`) |
| `minSdkVersion` | `26` (Android 8.0) |
| `targetSdkVersion` / `compileSdkVersion` | `36` (Android 16) |
| Dosya boyutu | ~24,0 MB (25.140.154 bayt; sıkıştırılmamış 71,89 MB) |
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

* **Yığın:** Kotlin, Jetpack Compose `1.7.6`, Material 3 `1.3.1`, Lifecycle `2.8.7`, Activity `1.9.3`, Core `1.15.0`, Glance AppWidget `1.1.1`, Media3, DataStore `1.0.0`, Palette `1.0.0`, SplashScreen `1.0.1`, OkHttp, Coil, Kotlin Coroutines `1.8.1`.
* **Modül Yapısı:** `com.sescep.app` altında **17 alt pakette 273 üst seviye sınıf**:
  `alarm`, `artwork`, `audio`, `backup`, `data`, `domain`, `lyrics`, `model`, `network`, `playback`, `provider`, `ringtone`, `tags`, `ui`, `update`, `visualizer`, `widget`.
* **Çalma ve Android Auto:** Media3 tabanlı `SesCepPlaybackService`, `automotive_app_desc.xml` (`media`), `AutoBrowseTree`.
* **Ses Motoru:** Ekolayzır, çıkış cihazına özel EQ profili (`DeviceEqProfileRouter`), Crossfade, ReplayGain, nakarat algılama (`ChorusDetector`), dalga formu (`WaveformExtractor`), spektrum görselleştirici (`SpectrumAnalyzer`, `VisualizerHub`).
* **Çevrimiçi Servisler:** `Sorbils/ritmoni-muzik` (`catalog.json`), Internet Archive, ccMixter, Wikimedia Commons, LrcLib (sözler), iTunes / MusicBrainz / Cover Art Archive (kapaklar).
* **Ek Özellikler:** Zil sesi kesici & kişiye özel zil sesi, müzik alarmı, geri almalı etiket düzenleyici (`TagFixer` / `TagUndoStore`), Wi-Fi kablosuz müzik aktarımı (`WifiTransferServer`), yedekleme/geri yükleme (`RitmoniBackupManager`), uygulama içi güncelleme (`UpdateChecker`), 4×1 ve 4×2 Glance widget'ları.

## 4. 2. Tur Derin İnceleme Bulguları

### A. Dağınık ve eski `User-Agent` metinleri (Yeni bulgu)
Uygulamada `SesCepUserAgent` sınıfı mevcut olmasına rağmen birden fazla modülde eski ve tutarsız sabit `User-Agent` dizeleri yer alıyor:
* `classes4.dex` (`lyrics/`): `Ritmoni/0.9 (personal)`
* `classes5.dex` (`alarm/` / `network/`): `Ritmoni/0.9 (Android personal music app; non-commercial)`
* `classes6.dex` (`playback/` / `ui/`): `Ritmoni/0.9 (Android personal music app)` ve `Ritmoni/0.9 (Android personal music app; non-commercial)`
* `classes9.dex` (`audio/` / `update/`): `Ritmoni/0.9.6`
* `classes10.dex` (`artwork/` / `backup/`): `Ritmoni/0.9 (Android personal music app)` ve `Ritmoni/0.9 (Android personal music app; https://github.com/sescep)`

**Öneri:** Tüm HTTP/Media3 isteklerini `SesCepUserAgent` üzerinden `BuildConfig.VERSION_NAME` ve güncel depo bağlantısıyla merkezileştirin.

### B. Kullanılmayan / eski bağımlılıklar (Yeni bulgu)
* `androidx.security:security-crypto:1.1.0-alpha06`: `classes2..11.dex` içindeki hiçbir `com.sescep.*` sınıfında `androidx.security.crypto` tip referansı veya `EncryptedSharedPreferences` / `MasterKey` çağrısı bulunamadı. Kullanılmıyorsa kaldırılması önerilir; kullanılıyorsa güncel stabil alternatife geçilmeli.
* `androidx.work:work-runtime-ktx:2.7.1`: Eski sürüm (geçişli olarak `room-runtime:2.2.5` getiriyor). Android 14–16 uyumluluğu için `2.9+` / `2.10+` önerilir.

### C. `assets/audio/ritim-test.mp3` (481.160 bayt)
* `classes7.dex` (`data/` — büyük olasılıkla örnek/katalog yükleme kodu) içinde doğrudan `"ritim-test.mp3"` referansı **bulunuyor**.
* Bu nedenle **doğrudan silmeyin**; önce `src/main` içinde gerçekten demo/yedek parça olarak gerekip gerekmediğini kontrol edin. Yalnızca geliştirme testi içinse referansı kaldırıp `src/debug/assets/audio/` altına taşıyın.

### D. İzinler ve Güvenlik (Olumlu + Dikkat Noktaları)
* **Olumlu ayarlar:**
  * `usesCleartextTraffic="false"` ve `network_security_config.xml` (`cleartextTrafficPermitted="false"`, yalnızca `system` sertifikaları).
  * `allowBackup="false"`.
  * `READ_EXTERNAL_STORAGE` (`maxSdkVersion=32`) ve `WRITE_EXTERNAL_STORAGE` (`maxSdkVersion=28`) doğru sınırlandırılmış.
  * `WifiTransferServer` / `WifiTransferPolicy`: Cihaz onay akışı (`approveDevice`, `denyDevice`), özel IPv4 kontrolü (`isPrivateIpv4`) ve `MAX_UPLOAD_BYTES` yükleme sınırı mevcut.
  * `UpdateManifestLogic`: `PackageInstaller` öncesinde `verifyFileSha256` ile SHA-256 doğrulaması mevcut. (Ek sertleştirme: güncelleme URL'sinde yalnızca `https://` zorunlu tutma ve imza sertifikası karşılaştırması eklenebilir.)
  * `MainActivity` intent filtreleri (`SEND` audio/zip, `SEND_MULTIPLE` audio, `VIEW` audio) düzgün tanımlanmış; diğer uygulama bileşenleri (`AlarmRingingActivity`, `AlarmPlaybackService`, `AlarmTriggerReceiver`, `AlarmBootReceiver`, `UpdateInstallResultReceiver`, `WidgetActionReceiver`) `exported="false"`.
* **Dikkat / Play Store notu:**
  * `READ_MEDIA_VIDEO` (`Mp4AudioExtractor`, `video/mp4`, `video/x-m4v`) video→ses çıkarma özelliği için gerçekten kullanılıyor. Google Play dağıtımı planlanıyorsa geniş medya izni yerine sistem **Photo Picker / SAF (`ACTION_OPEN_DOCUMENT`)** kullanımı değerlendirilmeli.
  * `REQUEST_INSTALL_PACKAGES`, `WRITE_SETTINGS`, `READ_CONTACTS` / `WRITE_CONTACTS`, `SCHEDULE_EXACT_ALARM`, `USE_FULL_SCREEN_INTENT` izinleri Play Store incelemesinde ek gerekçe gerektirebilir.
  * Debug derlemesinde `ui-test-manifest` (`1.7.6`) nedeniyle `androidx.activity.ComponentActivity` `exported="true"` olarak ekleniyor; `build.gradle.kts` içinde `debugImplementation` altında olduğu doğrulanmalı.

## 5. `catalog.json` Denetimi (`Sorbils/ritmoni-muzik`)

* **Toplam şarkı:** 186 (~829,7 MB)
* **Süre aralığı:** 129,2 – 225,4 sn (ortalama 192,4 sn)
* **Bütünlük:** 0 tekrarlanan `id`, 0 tekrarlanan `title`, 0 HTTP/şüpheli URL, 0 anormal süre/boyut.
* **Eksik `lyrics` ve `bpm` (3 şarkı):**
  * `pop-000` — *Her Anın Ritmi* (Pop)
  * `rap-000` — *Sokak Lambası* (Rap)
  * `turku-000` — *Dağlar Yol Verir* (Türkü)
* **Eksik/boş `mood` (97 şarkı):**
  * `Dertli Rap`: 38, `Türkü`: 28, `Duygusal Pop`: 16, `Arabesk`: 7, `Arabesk Rap`: 3, `Hip-hop`: 3, `Pop`: 1, `Rap`: 1.

## 6. Öncelikli Yayın Öncesi Kontrol Listesi

- [ ] Release derlemesinde `isMinifyEnabled = true` ve `isShrinkResources = true` açın (`*.dex` şu an 21,92 MB / açılmış 69,48 MB; `material-icons-extended` yükünü R8 küçültecektir).
- [ ] Tüm `User-Agent` başlıklarını `SesCepUserAgent` altında `BuildConfig.VERSION_NAME` ve güncel repo URL'siyle birleştirin.
- [ ] `androidx.security:security-crypto:1.1.0-alpha06` gerçekten kullanılmıyorsa kaldırın.
- [ ] `androidx.work:work-runtime-ktx` bağımlılığını `2.7.1` sürümünden `2.9+` / `2.10+` sürümüne güncelleyin (ve `WorkManager` kullanan kodları doğrulayın).
- [ ] `ui-test-manifest`'in yalnızca `debugImplementation` altında olduğundan emin olun.
- [ ] `ritim-test.mp3` referansını (`data/` paketi) inceleyin; üretimde gereksizse kaldırıp `src/debug/assets/audio/` altına taşıyın.
- [ ] `UpdateManifestLogic` içinde indirme/manifest URL'si için `https://` zorunluluğunu ve gerekirse APK imza kontrolünü doğrulayın.
- [ ] `catalog.json` içinde `pop-000`, `rap-000`, `turku-000` için eksik `lyrics`/`bpm` alanlarını ve isteğe bağlı olarak 97 şarkının `mood` alanlarını doldurun.
- [ ] Son kullanıcı dağıtımı için release keystore ile imzalanmış `release` APK/AAB üretin.
