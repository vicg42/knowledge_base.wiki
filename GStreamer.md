* Прием видео H.264 по UDP(порт:6004) и вывод в окно для просмотра
```
gst-launch-1.0 -v udpsrc port=6004 caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! rtph264depay ! decodebin ! videoconvert ! glimagesink
```

* Прием видео H.264 по UDP(порт:6004) и запись покадрово в файлы
```
gst-launch-1.0 -v udpsrc port=6004 caps = "application/x-rtp, encoding-name=(string)H264" ! rtph264depay ! decodebin ! videoconvert ! glimagesin
```
```
gst-launch-1.0 -v udpsrc port=6004 caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! rtph264depay ! decodebin ! videoconvert ! queue ! pngenc ! multifilesink location="frame%03d.png"
```