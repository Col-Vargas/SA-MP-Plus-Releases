# SA-MP+ Sürüm Geçmişi ve Yama Notları

## v0.21.0 — 2026-12-14 23:37 UTC+3

- **Protokol:** `v21` (`SAMP 0.3DL-R2`)
- **Kaynak Commit:** `950718a`
- **GitHub Release:** [v0.21.0](https://github.com/Col-Vargas/SA-MP-Plus-Releases/releases/tag/v0.21.0)

### Yama Notları / Patch Notes
- Herkese açık dağıtım deposu (Col-Vargas/SA-MP-Plus-Releases) ve SHA256SUMS.txt doğrulamalı otomatik güncelleme hattı aktif edildi.
- Başlatıcı otomatik güncelleyici düzeltmeleri: HTTP 404 şeffaflığı, sürüm enjeksiyonu (SAMP_RELEASE_VERSION), yerel yeni derlemeyi düşürme (downgrade) ve boş plan döngüsü koruması, temiz GTA kurulumunda otomatik orbisOriginal.dll yedekleme + orbisFile.dll kurulumu, stage_overlay anti-clobber koruması ve GTA klasörü seçildiğinde otomatik senkronizasyon eklendi.
- Oyun içi (sampplus.dll) arka plan güncelleme izleyici ve oyuncunun kontrolüne/ekranına etki etmeyen, ünlemli (!) nefes alan şeffaf güncelleme bildirimi pop-up'ı eklendi.
- Protokol v21 (SAMP 0.3DL-R2): sohbet geçmişi, dondurulmuş aktör AI, tek tuş Win minimize, respawn kamera kilidi, near-clip, ses ve sabit SA-MP dialog boyutu düzeltmeleri dahil edildi.

### SHA-256 Doğrulama Özetleri
```text
1dae1b0d2d9a33105e53989407f3b80fad402bd20385edd544c2fbae33d6f86b  samp-launcher.exe
7490dab6caa19a0040dfb26b3448856981a029efb7ce0dc3e36c666574addaa9  sampplus.dll
8e18d75366716f37ed5d1d942da9647445ddaf8393e0b67aa3ae73323063c57a  vorbisFile.dll
de264674f4177e409dbd2ef09eef560cdc98964422689cc38777f41e70d913ec  dxvk.conf
3cc4864320b2fb4791f129e4ef23705c963a72726059fdf8b1344531c8c13ff8  samp-server-windows-x64.exe
4ffac70614d18f8e71403a5562d30252819f0844a87c5a72be5fc74d63d4e88e  server.cfg.example
```

---
