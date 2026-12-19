---
title: Support
---

# StreamWatch Cam — Support / Поддержка

Contact / Почта: o.kulyk.dev@gmail.com

## Quick start (English)
1. iPhone and computer on the same Wi‑Fi (or USB cable + Personal Hotspot).
2. Open the app, allow Camera, Microphone and Local Network.
3. The app shows an address like `tcp://192.168.1.20:9000`.
4. OBS Studio → add source **Media Source** → untick *Local File* → paste the address as Input → set Input Format to `mpegts` if needed.
5. Optional: control panel in a browser at `http://IP:9001/` (zoom, exposure, white balance, bitrate…).

## FAQ
- **Black picture in OBS / no connection** — check same network; Wi‑Fi "client isolation" on the router must be off; accept the Local Network prompt (Settings → StreamWatch Cam → Local Network).
- **Picture freezes after the phone sleeps** — keep the phone on power with the screen on; the app dims the screen itself ("moon" button). In OBS Media Source tick *Restart playback when source becomes active*.
- **Delay** — set low-latency FFmpeg options in OBS; lower resolution or bitrate on weak Wi‑Fi.
- **Sound out of sync** — adjust *Sync Offset* in OBS Advanced Audio Properties.

## Быстрый старт (Русский)
1. iPhone и компьютер в одной Wi‑Fi (или кабель + «Режим модема»).
2. Откройте приложение, разрешите камеру, микрофон и локальную сеть.
3. Приложение покажет адрес вида `tcp://192.168.1.20:9000`.
4. OBS Studio → источник **Медиаисточник** → снять «Локальный файл» → вставить адрес в «Вход» → формат `mpegts`.
5. По желанию: панель управления в браузере `http://IP:9001/`.

## Частые вопросы
- **Чёрный экран в OBS** — проверьте одну сеть; на роутере выключите «изоляцию клиентов»; разрешите «Локальную сеть» (Настройки → StreamWatch Cam).
- **Картинка зависает после сна** — телефон на зарядке с включённым приложением; в OBS включите «Перезапускать воспроизведение при активации источника».
- **Задержка** — уменьшите разрешение/битрейт; в OBS задайте низкую задержку FFmpeg.
- **Звук не совпадает** — «Смещение синхронизации» в расширенных свойствах звука OBS.
