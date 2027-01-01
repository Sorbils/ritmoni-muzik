# Ritmoni Müzik

Ritmoni Müzik, **Ritmoni** uygulamasının ücretsiz müzik bölümüdür. Buradaki şarkıların tamamı **yapay zeka ile üretilmiştir** (Google Flow Music). Sözler Ritmoni için özgün olarak yazılmıştır. Şarkıların içinde Google'ın görünmez SynthID işareti bulunur; dosya etiketlerinde de "Yapay zeka ile üretildi" yazar.

Bu müzikler **ücretsizdir** ve **ticari olmayan** kullanım içindir. Ritmoni kazanç amacı gütmez.

## Nasıl kullanılır?

- Şarkı listesi: [`catalog.json`](catalog.json). Ritmoni uygulaması bu dosyayı okur.
- Ses dosyaları ve kapaklar: [songs-v1 sürümü](https://github.com/Sorbils/ritmoni-muzik/releases/tag/songs-v1) içinde `<id>.mp3` ve `<id>.jpg` adıyla durur.
- Her şarkı yayına girmeden önce otomatik kontrolden geçer: süre, uzun sessizlik, ses seviyesi (-14 LUFS), kırpılma ve sözlerin doğru söylenip söylenmediği (konuşma tanıma ile).

## Türler ve şarkı sayısı

Toplam **186** onaylı şarkı.

| Tür | Şarkı |
|---|---|
| Pop | 11 |
| Rap | 11 |
| Türkü | 41 |
| Arabesk | 17 |
| Slow | 10 |
| Halay | 10 |
| Lo-fi | 10 |
| Akustik | 10 |
| Hip-hop | 3 |
| Arabesk Rap | 3 |
| Klasik Pop | 3 |
| Dertli Rap | 38 |
| Duygusal Pop | 19 |

_Son güncelleme: 2027-01-01T17:11:50+03:00_

## Geliştirici Notları (Ritmoni v0.9.6 İncelemesi)

- **APK İnceleme ve Katalog Denetimi:** [`APK-INCELEME.md`](APK-INCELEME.md)
- **Hazır AI Düzeltme Promptu:** [`AI-DUZELTME-PROMPTU.md`](AI-DUZELTME-PROMPTU.md)
- **Sürümler (Releases):** [github.com/Sorbils/ritmoni-muzik/releases](https://github.com/Sorbils/ritmoni-muzik/releases)
