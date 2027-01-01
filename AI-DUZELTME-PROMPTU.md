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

---

## Faz 2 / İsteğe Bağlı Geliştirme Promptu (Önce Faz 1 Bitince)

Faz 1 düzeltmeleri tamamlandıktan ve derleme yeşil geçtikten sonra aşağıdaki prompttan **istediğin maddeleri seçerek** (veya tamamını aşama aşama) uygulatabilirsin:

```markdown
Ritmoni Android projemde (`com.sescep.app`, v0.9.6) Faz 1 düzeltmeleri tamamlandı. Şimdi aşağıdaki Faz 2 / isteğe bağlı geliştirmeleri küçük, güvenli, test edilebilir adımlarla uygula.

ÖNEMLİ: Şu özellikler projede ZATEN VAR — yeniden yazma, bozma ve mevcut yapıyı yeniden kullan:
`gapless`, `playbackSpeed`, `preamp`, `BassBoost`/`Virtualizer`/`LoudnessEnhancer`, `fadeIn`/`fadeOut`, `sleep fade`, `M3U/M3U8` dışa aktarma, `CSV`, `QR`, `Wrapped`, çift şarkı bulucu, klasör filtreleme, `Wi-Fi only`, `USLT` (gömülü söz okuma), `APIC` (gömülü kapak), `batchTag`, `undo`, `collage` kapak, `Turkish` karakter eşleme, `hapticFeedback`, `swipe/drag`, `bookmark`, `ChorusDetector`, `math`/`snooze` alarm, `CommandButton`, `history`, `audiobook`, `bitDepth`/`sampleRate`, `lockscreen` ve yapay zeka açıklaması.

Tam referans: https://github.com/Sorbils/ritmoni-muzik/blob/main/APK-INCELEME.md#7-ek-%C3%B6neriler--faz-2--i%CC%87ste%C4%9Fe-ba%C4%9Fl%C4%B1-yol-haritas%C4%B1

### Faz 2A — Öncelikli Kalite ve Günlük Kullanım
1. **Kuyruk ve kalınan yeri kalıcı kaydetme:** Uygulama kapatılıp açıldığında aktif kuyruk, shuffle durumu ve şarkıdaki tam saniyeyi geri yükle.
2. **Çalma listesi ve kuyrukta sürükle–bırak sıralama (`reorder`).**
3. **Yerel çökme/hata günlüğü:** Dışarı veri göndermeyen `UncaughtExceptionHandler` + Ayarlar'da *"Son hata günlüğünü kopyala/paylaş"* seçeneği.
4. **Pil optimizasyonu / arka plan rehberi:** Xiaomi/Samsung/Huawei cihazlarda alarm ve çalmanın kapanmaması için `isIgnoringBatteryOptimizations` kontrolü + yönlendirme ekranı.
5. **Üçüncü parti lisans dosyasını güncelle:** `assets/licenses/third_party_licenses.txt` içine eksik `OkHttp`, `Glance`, `DataStore`, `WorkManager` ve dış servis atıflarını ekle (veya `AboutLibraries` kur).
6. **Baseline Profile (`baseline.prof`)** ekle ve release'te R8 `mapping.txt` arşivleme notu oluştur.
7. **Gizlilik Politikası:** Uygulama içi bağlantı + tek sayfalık `PRIVACY.md` taslağı (izin amaçları + dış servis çağrıları).

### Faz 2B — Ses, Alarm ve Arayüz İyileştirmeleri
8. **Yavaşça yükselen alarm sesi (Gentle Wake)** (30–60 sn kademeli ses artışı; isteğe bağlı TTS saat anonsu).
9. **A–B döngü**, **sessizliği atlama (`skipSilenceEnabled`)**, **sol–sağ kanal dengesi**, **LRC zaman ofseti (`-0.5s`/`+0.5s`)** ve **yerel söz düzenleme**.
10. **Uzun kayıt/sesli kitapta (10+ dk) otomatik kaldığın yerden devam etme.**
11. **AMOLED saf siyah tema (`#000000`)**, isteğe bağlı **Material You** (Android 12+ dinamik renk) ve **Battery Saver** modunda sade görselleştirici.
12. **Uygulama kısayolları (`shortcuts.xml`)**, **Quick Settings kutucuğu (`TileService`)**, **widget `previewLayout`/`previewImage`** ve **`fontScale` (%130–%150) taşma kontrolü**.
13. **Yazım hatasına toleranslı (fuzzy) arama** ve `feat.`/`&` sanatçı gruplama.

### Faz 2C — Ritmoni Müzik (186 Şarkı), Büyüme ve Otomasyon
14. **Toplu çevrimdışı indirme** (tür / liste + toplam boyut göstergesi).
15. **Sonsuz çalma / "Benzerini Çal" radyosu** (`genre` + `mood` + `bpm`).
16. **Mevcut `ChorusDetector` ile "15 sn Nakarat Önizleme"** keşfet modu.
17. **Şarkı sözü paylaşım kartı** (kapak rengiyle Story/WhatsApp görseli).
18. **`catalog.json` uyumlu opsiyonel alanlar:** `syncedLyrics`/`lrc`, `sha256`, `lang`, `addedAt`, `featured` ve "Bunu Gösterme" gizleme listesi.
19. **Zaman bazlı akıllı listeler** (*uzun süredir çalmadığın favoriler*, *haftanın en çokları*, *geçen yıl bugün*).
20. **Geliştirici / CI:** `debugImplementation` altında `LeakCanary` + `StrictMode` ve GitHub Actions CI (`test` + `lint` + `assembleRelease` boyut kontrolü).

### Uzun Vadeli (İsteğe Bağlı)
- GitHub Pages paylaşılabilir şarkı oynatıcı + App Link, Google Drive (`drive.file`)/WebDAV kişisel bulut yedeği, ListenBrainz scrobbling, AutoEQ/parametrik EQ, ayrı `pitch` ayarı, sesli arama, tablet/katlanabilir `NavigationRail` düzeni, `values-en` İngilizce arayüz, Wear OS, Chromecast, sürüş modu, kulaklık tuşu özelleştirme.

### Çıktı Kuralları
- Önce hangi maddeleri uygulayacağını planla, her maddeyi ayrı küçük commit/diff hâlinde yap.
- Mevcut `catalog.json` şeması ve kullanıcı verileriyle geriye dönük uyumluluğu bozma.
- `com.sescep.app` paket adını **ben açıkça onaylamadan değiştirme**.
- Sonunda derleme, test ve yeni APK boyut özetini paylaş.
```
