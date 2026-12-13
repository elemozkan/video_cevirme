# HEVC → MP4 Otomatik Video Dönüştürücü

Windows üzerinde bir klasördeki `.mp4`, `.mkv`, `.mov`, `.avi` ve `.webm` videolarını **FFmpeg** kullanarak tek tıkla evrensel **H.264 (video) + AAC (ses)** formatında MP4'e dönüştüren toplu iş (`.bat`) aracı.

## Özellikler
- Klasördeki tüm desteklenen video formatlarını otomatik tarar ve sırayla dönüştürür.
- Orijinal dosyaları bozmaz; çıktıları `Cevrilen_Videolar` klasörüne `_converted.mp4` ekiyle kaydeder.
- Türkçe karakter destekli (UTF-8) konsol çıktısı sunar.

## Gereksinimler
- [FFmpeg](https://ffmpeg.org/download.html) (Windows PATH'e ekli olmalı veya `ffmpeg.exe` dosyası `.bat` dosyasıyla aynı klasörde bulunmalı).
  - PowerShell ile hızlı kurulum: `winget install Gyan.FFmpeg`

## Kullanım
1. `donustur.bat` dosyasını videolarının bulunduğu klasöre kopyala.
2. Dosyaya çift tıkla.
3. İşlem bittiğinde dönüştürülen videoları `Cevrilen_Videolar` klasöründe bulabilirsin.
