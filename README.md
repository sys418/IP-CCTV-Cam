# CCTV Camera

**Local IP camera — version 2.1**

## Download

[Download APK](https://github.com/sys418/IP-CCTV-Cam/releases/latest/download/CCTV-Camera.apk)

## About

CCTV Camera turns a phone into a local IP CCTV camera. The camera phone runs the server, settings, detection, and recording. A second phone watches and controls it from a web browser on the same Wi-Fi or hotspot — simply open the IP address shown in the app.

There is no cloud service, no internet connection, and no account: video stays on your local network.

## Features

- Live browser viewer with fullscreen and full controls: record, photo, torch, camera switch, night boost, audio, zoom, quality, and sensitivity
- Small, efficient recordings: 640x480, quality 26, 15 FPS by default; MP4 (H.264 + AAC) in 1-minute chunks, about 3.7 MB per minute, with automatic cleanup when free space runs low
- CCTV overlay burned into the video: camera name, timestamp, and resolution/FPS, present in the stream, snapshots, and recordings
- Record Normal for clean video, and Record Motion with the motion box and percentage burned into the recording (`_MOTION` file suffix)
- Motion Detection with motion, sound, and light-change meters and an event log
- Recording continues on the camera phone even if the viewer disconnects, with Refresh and auto-reconnect in the browser
- Background operation through a foreground service, with anti-kill options and an optional Root Mode
- English by default with Indonesian available
- Built with the pure Android framework and zero external libraries

## How to use

1. Connect the camera phone and the viewer phone to the same Wi-Fi or hotspot.
2. Tap **START CCTV** on the camera phone.
3. Open the IP address shown in the app in the viewer phone browser.
4. Watch and control from the browser. Recordings are saved on the camera phone in `Movies/CCTVCamera` and are visible in the Gallery.

## Privacy and notes

All video stays on your local network. Login/PIN is off by default, so anyone connected to the same Wi-Fi can watch and control the camera. Enable login in Local broadcasting if other people use your Wi-Fi.

> Night mode is a light and exposure boost. It is not infrared night vision.

Requires Android 9 or newer on the camera phone.

## Website

[www.guanyinlite.my.id](https://www.guanyinlite.my.id)
