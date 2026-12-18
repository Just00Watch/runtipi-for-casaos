# CasaOS tətbiqləri — RunTipi mağazası

Bu repo, CasaOS App Store-dakı **RunTipi-də olmayan** tətbiqlərin
RunTipi formatına avtomatik çevrilməsi ilə yaradılıb
(`casaos2runtipi.py` skripti, 2026-12-11).

## Quraşdırma (RunTipi)
1. Bu repo-nu GitHub-da **public** olaraq paylaşın.
2. RunTipi → **Settings → App Stores → Add App Store**
3. URL: `https://github.com/<istifadəçi-adınız>/<repo-adınız>`
4. Yadda saxlayın — tətbiqlər App Store-da görünəcək.

## Qeydlər
- **Portlar**: hər tətbiqin `port` (web UI) sahəsi avtomatik təyin olunub,
  RunTipi-nin rəsmi mağazası ilə toqquşmur.
- **Logo**: CasaOS ikonlarından avtomatik 512x512 `logo.jpg` yaradılıb.
- **Hardware (device) qeydləri**: uyğunluq üçün silinib; lazım olsa
  `docker-compose.yml`-ə əl ilə əlavə edin (məs. `/dev/dri`).
- **Əlavə portlar** (DLNA, torrent və s.): CasaOS-dəki host portları
  saxlanılıb; toqquşma olduqda avtomatik boş porta keçirilib.
- **Dəyişənlər**: `PUID/PGID=1000`, `TZ` avtomatik; digər dəyişənlər
  RunTipi UI-də form sahəsi kimi çıxır (`form_fields`).
- Mənbə skript: https://github.com/IceWhaleTech/CasaOS-AppStore (main)

Tətbiq sayı: 110
