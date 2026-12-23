🇬🇧 English | [🇮🇹 Italiano](README.it.md)

<p align="center"><img src="immagini/rivela360-logo-horizontal-en.svg" alt="Rivela 360" width="520"></p>

# Rivela 360

<p align="center">
<a href="releases/update.json"><img alt="version" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fandneg7%2Frivela360-mg4%2Fmain%2Freleases%2Fupdate.json&query=%24.channels.beta.versionName&label=version&logo=github&color=1e6eeb"></a>
<a href="https://github.com/andneg7/rivela360-mg4/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/andneg7/rivela360-mg4?logo=github&style=flat"></a>
<img alt="Android" src="https://img.shields.io/badge/Android-9-3ddc84?logo=android&logoColor=white">
<img alt="MG4" src="https://img.shields.io/badge/MG4-Electric-e4002b">
<img alt="Experimental beta" src="https://img.shields.io/badge/STATUS-EXPERIMENTAL%20BETA-e8590c?style=flat">
<img alt="Freeware" src="https://img.shields.io/badge/Freeware-free-2ea44f">
<a href="https://github.com/andneg7/rivela360-mg4/issues"><img alt="Issues" src="https://img.shields.io/github/issues/andneg7/rivela360-mg4?logo=github&label=issues"></a>
<a href="https://github.com/andneg7/rivela360-mg4/releases"><img alt="Download" src="https://img.shields.io/github/downloads/andneg7/rivela360-mg4/total?logo=github&label=download"></a>
</p>

<p align="center"><a href="https://t.me/+nQKWF_vDu9A3ZDZk"><img alt="Join the Rivela 360 Telegram group" src="https://img.shields.io/badge/💬%20Join%20the%20group-Telegram-26a5e4?logo=telegram&logoColor=white&style=for-the-badge"></a></p>

<p align="center"><a href="https://ko-fi.com/rivela360"><img alt="Buy me a coffee on Ko-fi" src="https://img.shields.io/badge/☕%20Buy%20me%20a%20coffee-Ko--fi-ff5e5b?logo=kofi&logoColor=white&style=for-the-badge"></a> <a href="https://www.paypal.me/anegri18"><img alt="Donate with PayPal" src="https://img.shields.io/badge/Donate-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge"></a><br><sub>Rivela 360 is free and made by one person in his spare time. If it saved you a scratch, buy me a coffee ☕</sub></p>

**An alternative 360° view for the MG4 Electric.** An independent, free project that replaces the stock 360° view with a clearer one, a 3D model of the car and many extra features.

> [!WARNING]
> **Beta version.** Rivela 360 is a hobby project still being tested, used so far on a few cars. It may contain some bugs or behave unexpectedly, especially after an update. The stock 360 can be restored at any time from the settings.

> [!IMPORTANT]
> **It is a driving aid, not a replacement.** Images, lines and distances help a lot, but they can be inaccurate or late: always check the mirrors and look outside the window too. Responsibility for the manoeuvre stays with the driver.
>
> The app takes the place of a stock feature and uses system permissions: installation and use are at your own risk and may affect the warranty. Do your first test stationary, in P. The details are in the [**Warnings and liability**](DISCLAIMER.en.md), which you accept by installing it.

> **Personal, unofficial project, not affiliated with MG Motor or SAIC.**
>
> 🔬 Tested mainly on an **MG4 Electric Luxury MY23, FICM head unit, firmware SWI68 R67 and SWI133, Android 9**.
>
> | Firmware | Status |
> |---|---|
> | **SWI68 R67** | ✅ **Tested** |
> | **SWI133** | ✅ **Tested** (by a tester). Same Android 9 base, same stock 360 app, same system signature |
> | Others | ❓ Unknown |

## What it does
- **360° top view** built from the 4 cameras, with the car drawn in the middle in the 8 MG4 colours (black or body-coloured roof).
- **3D view** with a model of the car: turn it with one finger; it has lights, indicators and wheels that steer and turn (even at a crawl). Three wheel choices: X-Power, Luxury/Trophy 18″ and Luxury MY22 17″.
- **Dynamic guide lines** that follow the steering wheel, in two styles (Classic and Modern), with marks at 1, 2 and 3 m.
- **Parking sensors** with the distance in cm, **automatic zoom** on the obstacle and **cross-traffic** warning in reverse.
- **3D parking sensor curtains** in the rear camera and in the 3D view: coloured curtains next to the bumper, green, yellow or red depending on the distance. You see at a glance which side the obstacle is on and how close it is.
- **Transparent car** (test): under the car you see the road the cameras saw a moment earlier, and the car becomes see-through little by little. Works up to 8 km/h; a slider chooses how see-through it becomes. Where the road has not been seen yet, the car stays solid.
- **Wheel view**: four straightened windows next to the wheels, with a red line on the edge of the car, to get close to kerbs without touching tyres and rims.
- **Car wash mode**: two blue bands show where the front wheels will go.
- **Original or Panoramic camera view**, chosen per camera: Panoramic has straight lines and no black corners.
- **New, in testing (Beta channel, 2.7.3)**, all off by default:
  - **Reverse retrace**: in reverse, it shows how to drive back along the path you have just taken, with an animated steering wheel.
  - **Blind spot on the instrument cluster**: with the turn signal on, the side camera appears on the cluster.
  - **Distances in the sensor boxes**, in centimetres.
  - **Narrow passages**: the two side cameras looking ahead, with two lines as wide as the car.
- **Automatic opening** in reverse and with the indicators, with adjustable opening and closing speeds.
- **Safety net**: if the image does not arrive within 2.5 seconds in reverse, the stock 360 opens.
- **Photos, videos and automatic recording of manoeuvres**, also to a USB stick; videos show the Rivela 360 mark and the car's speed.
- **Log on the USB stick**: the event log is saved on the USB stick (last 14 days) and is never sent automatically.
- **Animated explanations** in the settings ("i" button) and **over-the-air updates** from this page.
- **Works with MG4-360-Camera-App** by jamakr4: when Rivela opens the cameras it asks the other app to release them and hands them back when it closes.
- **Video surveillance with [MG4 Control](https://github.com/SliDeeN/MG4Control)**: while MG4 Control's surveillance is on, Rivela records the 4 cameras to the USB stick, also in **parking mode** (Time-lapse + events).
- **Sentinel** (test): during surveillance, if a person or a vehicle comes close to the car, or someone knocks into it, a photo of the 4 cameras arrives on your phone. Recognition with artificial intelligence inside the car, no internet needed.
- **Phone alerts** with **Telegram** or **ntfy**, connected with a QR code on the car screen.
- Languages: English, Italian, German, French, Spanish and Czech.

## How to use it
A tour of the app, in the order you meet it in the car. The pictures are real screenshots from the author's car, with version 2.70 beta 1.

### In reverse
When you select reverse the app opens by itself. On the left there is the **top view**, rebuilt from the four cameras with the car drawn in the middle; on the right the **rear camera** image.

As you turn the steering wheel, the **lines** move and show where the car will go. The marks show 1, 2 and 3 metres from the bumper.

![Reverse: top view and rear camera with the lines and the sensor at 1.4 m](immagini/guida-retro-linee.jpg)

Near the bumper the **sensor bars** appear, with the obstacle distance in centimetres: green, then yellow, then red. In the rear camera image the bars become **3D curtains**. When an obstacle is close, the top view **zooms in by itself** on that spot ("Automatic zoom on the obstacle").

![Reverse: obstacle at 45 cm, automatic zoom on the top view](immagini/guida-sensori-zoom.jpg)

#### 3D parking sensor curtains
> [!TIP]
> In the **rear camera** and in the **3D view** the parking sensors are **coloured 3D curtains** next to the bumper: **green** when the obstacle is far, then **yellow**, then **red** when it is close. Even without reading the numbers, the colour and position of the curtain tell you straight away **which side** the obstacle is on and **how much room** is left.

#### Reverse retrace (test, 2.7.3 beta)
Handy when you have to back out the way you came in: an alley, a car park, a courtyard. The app remembers the last **50 m driven forwards** (below 35 km/h), even when it is closed. In reverse, the **“↶ Retrace”** button appears on the rear camera: the path is drawn in light blue and a drawn steering wheel shows how far to turn. Turn it on in *Settings › Reverse*.

> [!CAUTION]
> The position is **estimated**: the error grows with distance and new obstacles are not detected. The app does not move the steering wheel. Always look around the car.

#### Distances in the sensor boxes (test, 2.7.3 beta)
In *Settings › Reverse* you can show the distance in cm inside each sensor box. The car gives exact centimetres only for the nearest obstacle: in the other boxes the number is approximate and starts with **~**.

### Changing view
- **Camera:** tap the area around the car you want to see: front, rear or one of the sides.
- **Wide view:** the button at the bottom right shows more space around the car.
- **Lens:** the lens button zooms in on the area you are interested in.
- **Tap on the roof:** a tap on the roof of the car brings the view closer in steps (close, very close, then back to normal).

### 3D view
The **cube** button opens the 3D view: you see the car from outside and turn it with one finger to look at it from every side. Use two fingers to get closer; very close up, the car becomes transparent and you can see what is underneath.

The model shows lights, indicators and wheels that steer. The **3D sensor curtains** are here too: turn the car and you see them from every side.

![3D view in reverse: obstacle at 30 cm, red and yellow curtains](immagini/guida-3d-sensori.jpg)

In the settings you choose the car colour and the wheels, and the model changes straight away:

![3D view with the orange car](immagini/guida-3d-colori.jpg)

### Transparent car (test)
Normally the area under the car is black: no camera can see it. With the **transparent car** the app remembers the road the cameras saw a moment earlier and, as the car drives over it, shows it underneath. The car becomes see-through little by little, and you see lines, drain covers or the kerb edge even when they are under the body.

![Transparent car off and on (illustration): with it on, the drain cover and the lines under the car are visible](immagini/transparent-car-illustration.png)

It works in the 360° view and in the 3D view. Turn it on or off with the button on the 360° view (third at top right) or in Settings › 360° view › Car, where the "i" explains it with an animation. It pauses above 8 km/h and comes back below 6. On the same page a slider chooses how see-through the car becomes (30–100%, default 70%).

From 2.7.1 beta 1 the car becomes see-through **only where the road is remembered**: where the cameras have not seen it yet, the car stays solid, with a soft edge. At a crawl, when the car reports speed 0 (below about 0.3 km/h), the road keeps moving following the cameras.

> [!CAUTION]
> It is a **memory, not a live image**: anything that gets under the car later (a stone, an animal) is **not shown**. Never rely on this view alone.

### Wheel view
The **rim** button opens the wheel view: straightened images with a **red line** along the edge of the car. It helps you get close to the kerb without touching tyres and rims. Each window closes with its own X; one tap **enlarges** it, another makes it small again.

The view can also open **by itself** at low speed, when you turn the steering wheel almost to full lock: handy when parallel parking.

**Parallel parking:** as you slot into the space, the windows show the kerb next to each wheel and the red line tells you how much room is left. One tap enlarges the wheel you are interested in.

![Parallel parking: the four wheel view windows, with the kerb and the red line](immagini/guida-parallelo-ruote.jpg)

**Video (1 min 29 s):** parallel parking from start to finish. Click the picture to watch it on YouTube.

[![YouTube video: parallel parking with the wheel view](immagini/video-parcheggio-parallelo.jpg)](https://youtu.be/g0i7RoX5Mp8)

![Wheel view: four windows with the red line on the edge of the car](immagini/guida-vista-ruote.jpg)

### Car wash
To drive into a car wash tunnel there is the **car wash mode**: two blue bands show where the front wheels will go and help you line up with the rails.

![Car wash mode inside the tunnel: the blue bands on the rails, with marks at 1, 2 and 3 m](immagini/guida-autolavaggio.jpg)

**Video (39 s):** driving into the car wash tunnel with the blue bands. Click the picture to watch it on YouTube.

[![YouTube video: car wash mode](immagini/video-autolavaggio.jpg)](https://youtu.be/NuJO1H80DHk)

### Driving forward
With the **indicator** on, at low speed, the app shows the camera on that side. You can also open it by hand from its icon, at any speed: with the front camera you can see right in front of the bonnet.

![Front camera driving forward](immagini/guida-marcia-avanti.jpg)

#### Blind spot on the instrument cluster (test, 2.7.3 beta)
With Rivela closed, when you use the **turn signal** the instrument cluster shows the side camera of that side, aimed at the next lane and mirrored like a wing mirror. Turn it on in *Settings › Forward (D)*, where you choose the minimum speed, the cluster page (Navigation, Media or both) and the calibration (only when stationary, in P). While the image is visible, dashcams using the same cameras are paused.

> [!CAUTION]
> It is only an aid: it **does not detect vehicles** and does not replace the mirrors or looking yourself.

#### Narrow passages (test, 2.7.3 beta)
For car park barriers, gates and tight garages. In D, below 10 km/h, a button on the camera shows the **two side cameras looking ahead**, with the front camera in a central window. Two yellow lines show how wide the car is with its mirrors (plus a margin you choose), along the steering path. Turn it on in *Settings › Forward (D)*; it never opens by itself.

### Video surveillance (MG4 Control)
Parked-car surveillance is started from **[MG4 Control](https://github.com/SliDeeN/MG4Control)**, the app by **Paul (SliDeeN)**: *Car guardian › Surveillance camera*. While it is on, Rivela records the **4 cameras in the background** (the screen stays with MG4 Control), in one video split into four with date, time, GPS position and the Rivela 360 mark, in 5-minute files, in the `MG4-360/surveillance` folder of the USB stick (with «Save to USB stick only», on by default, it does not record without a stick; if you turn it off, without a stick it goes to the internal memory). In Rivela: *Settings › General › Video surveillance* to turn it on or off, see the last recording and open the videos.

From 2.70 beta 6 you choose the **video quality** (Low, Medium, High) and the **frames per second** (10, 15, 25), with the space they take; Rivela shows the free space on the USB stick and the hours of recording left, and when the stick is full it stops (standard) or **deletes the oldest videos**, like a dashcam. On test: **photos of the 4 cameras on your Telegram** and **live view on your home Wi-Fi** (instructions in the [guide](GUIDE.en.md#telegram-photos-and-live-view-video-surveillance)).

New in 2.7.1 beta 1 and beta 3, in *Settings › Video surveillance*:
- **Sentinel (test):** while MG4 Control guards the car, Rivela watches the area around it. If an artificial intelligence model, running inside the head unit without internet, recognises a person (or a vehicle, if chosen), a photo of the 4 cameras with an orange box, the side and the time arrives on your phone. Objects that stay still (parked cars, a camper in front) are ignored: a person is alerted after a few seconds of real movement, a vehicle only when it arrives and stops near the car. You choose the distance (1, 2 or 3 m), the sensitivity and what to detect (people, or people and vehicles); alert photos can also be saved to the USB stick. Off by default. The **«Sentinel test»** button (only in P) turns it on for 2 minutes, to check that the alert arrives.
- **Impact detection (test, 2.7.1 beta 3):** during surveillance the head unit's accelerometer is read 50 times per second. A knock on the car above the threshold sends an alert with a photo of the 4 cameras to your phone and records full-frame video for 30 s. Three levels (Low, Medium, High), off by default. It works only while surveillance keeps the head unit on.
- **Wait before alerts (2.7.1 beta 3):** 30 s, 1 min (default), 2 or 5 min after surveillance starts, for the Sentinel and for knocks: time to lock the car and walk away. During the wait the video is recorded anyway, but no alert is sent. The start message on the phone says after how long the alerts begin.
- **Phone alerts:** **Telegram** (with your own bot) and **[ntfy](https://ntfy.sh)** (free, open-source app, no bot), each with its own switch, plus a general **«Remote sending»** switch (on by default) that turns all remote sending off. They connect with a **QR code** on the car screen: the `telegram.txt` file is no longer needed. From the phone you can ask for a photo and the status. With **«Wi-Fi only»** the car's network (4G) is not used; a counter shows the data used.
- **Parking mode** Time-lapse + events: with nobody around, 1 frame per second is recorded (much less space); when the AI sees a person or a vehicle, full frame rate comes back for 30 s. Off by default.
- **Stick to use:** with several USB sticks plugged in, you choose where photos, videos and surveillance are saved (*Settings › General › Recordings*).
- **Data used:** an alert photo (the 4 cameras in one picture) weighs about **160 KB**, so 100 alerts use about 16 MB of the car's data. The size changes a little with the scene.

Sentinel settings (*Settings › Video surveillance*):

![Sentinel settings: motion sensors, impact detection, wait before alerts, distance and what to detect](immagini/sentinel-settings-en-1.png)

![Sentinel settings: save alert photos to the stick, Sentinel test and phone alerts](immagini/sentinel-settings-en-2.png)

> [!NOTE]
> The Sentinel is an aid, not an alarm: it can miss someone (darkness, rain, blind spots) and can give some useless alerts.

### Settings
They open from the **gear** at the bottom left and are split into nine tabs. The most useful things:

- **Opening and closing:** what opens with reverse and the indicators, **Rivela 360 or the stock 360**. From here you can go back to the stock 360 at any time. If you open the app by hand, it can stay open until you close it.
- **Reverse** and **Drive:** guide lines, line style (Classic or Modern) and automatic zoom on the obstacle, with the distance it starts at. The new test features are here too (retrace, distances in the boxes, narrow passages, blind spot).
- **360° view** and **3D view:** car and roof colour, wheels, lights and brightness of the 3D model. In the top view you can also hide the wheels drawn on the car (2.7.3 beta).
- **Tests and advanced:** stationary tests (simulated reverse, sensors, cross traffic) and the view of each camera, **Original** or **Panoramic** (from 2.7.3 beta 3 also **Wide** for the front camera).
- **Updates:** the app updates over the air from this GitHub page; here you can also read again what is new in each version.

If you are unsure about an option, tap the **"i"** next to it: a short animation explains what it does.

![Settings: opening and closing](immagini/impostazioni-apertura.jpg)
![Settings: reverse](immagini/impostazioni-retromarcia.jpg)
![Settings: 3D view](immagini/impostazioni-vista-3d.jpg)
![Settings: tests and advanced](immagini/impostazioni-prove-avanzate.jpg)

> [!NOTE]
> The features marked **“2.7.3 beta”** are only on the **Beta** channel (*Settings › Updates*). They are new: try them calmly first, in an open space.

## Installing
The step-by-step guide, including how to go back to the stock 360, is in [**GUIDE.en.md**](GUIDE.en.md). In short:
1. Download the APK of the **recommended version** from the [**Releases**](https://github.com/andneg7/rivela360-mg4/releases/latest) page (*Assets* section). Newer betas are in the [`releases/`](releases/) folder.
2. Copy it to a USB stick, open it from the car's file manager and tap *Install*.
3. On first launch, stationary in P, read and accept the warnings. Do a first test while stationary before using it to manoeuvre.

> [!NOTE]
> **After switching the car on, wait for the infotainment to finish booting.** Rivela 360 is only available once the boot is complete. In the meantime, when reversing, the stock fast rear camera (fast RVC) is there: it is independent of Android and works even while it boots.

## Going back to the stock 360
Before uninstalling the app or doing an MG firmware update: *Settings › Reversing and turn signals open › The stock 360*. Full details are in the [guide](GUIDE.en.md#going-back-to-the-stock-360).

## How the 3D view works
The projection of the cameras onto the "bowl", the distortions and the limits of the 4 cameras are explained in [**PROJECTION-3D.en.md**](PROJECTION-3D.en.md).

## Technical notes
How the cameras, firmware, stock 360° app, fast rear-view camera and car data work, with what we verified in the car: [**TECHNICAL-NOTES.en.md**](TECHNICAL-NOTES.en.md).

## Beta testing
Want to help test it? The instructions, with the list of tests and the form for your result, are in [**BETATEST.en.md**](BETATEST.en.md).

## Community
Questions, tips and news from other owners: join the **[Rivela 360 MG4 - Official Group](https://t.me/+nQKWF_vDu9A3ZDZk)** on Telegram.

## Reporting a problem
Settings › *Tests and advanced* › Diagnostics › *Save and send diagnostic logs*: the file is saved to `Download/MG4-360-log`. Open a [GitHub Issue](https://github.com/andneg7/rivela360-mg4/issues/new) and attach the file, stating the car model and year, firmware, app version and what you were doing. Issues are public: no personal data.

## Updates
The app checks for updates from this repository (Settings › Updates). The list of versions is in [`releases/`](releases/). There are two channels: **Stable** (default) and **Beta**, which gets test builds first. After each update the app shows a **What's new** window once, with what has changed (you can read it again in Settings › Updates).

## Freeware and donations
**Rivela 360 is freeware**: free to download and use, with no ads, no paid features and no sign-up. It is not open source (the code is not published).
If it is useful to you and you want to support the work, you can **buy me a coffee** on Ko-fi (or via PayPal): it is a free, optional donation. It entitles you to nothing extra: no extra features, no guaranteed support, no priority.
Since 2.70 beta 5 the «Buy me a coffee» box is also in the app (what's new window and Settings › Updates), with a QR code to scan with your phone.

<p align="center"><a href="https://ko-fi.com/rivela360"><img alt="Buy me a coffee on Ko-fi" src="https://img.shields.io/badge/☕%20Buy%20me%20a%20coffee-Ko--fi-ff5e5b?logo=kofi&logoColor=white&style=for-the-badge"></a> <a href="https://www.paypal.me/anegri18"><img alt="Donate with PayPal" src="https://img.shields.io/badge/Donate-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge"></a></p>

## License and credits
Full text of the terms: [**LICENSE**](LICENSE).

- **Rivela 360** is free for personal, non-commercial use. The source code is not published. Selling it or distributing it for a fee is not allowed.
- **3D car model**: "[2025 MG MG4 (GLB)(mgmotor.com.mx)](https://sketchfab.com/3d-models/2025-mg-mg4-glbmgmotorcommx-ee2e3b0e1a7b481cb2c08e6fc6d2ed9e)" by **MattDoesBlender** (Sketchfab), licensed [**CC BY-NC-SA 4.0**](https://creativecommons.org/licenses/by-nc-sa/4.0/). The `car3d-pub-*.bin` files are **modified** versions: simplified (from about 1.1 million to about 430,000–550,000 triangles), split into groups and reordered for the graphics chip, with the bodywork recoloured, the interior removed, and manufacturer logos and number plates removed. The X-Power wheels are the model's own, with coloured brake calipers; for Luxury/Trophy 18″ and Luxury MY22 17″ the rim is an image applied to the wheel disc, with a logo-free centre cap and tyres in proportion. The top-view car images used by the app are also rendered from this model. They are distributed under the same license: non-commercial use only, with this attribution.
- **Wheel view**: idea from [MG4-360-Camera-App](https://github.com/jamakr4/MG4-360-Camera-App) by **jamakr4**, with his permission. The code is our own. The camera hand-over between the two apps (Release/Resume) was also developed with him.
- **Video surveillance**: recording is started and stopped by [MG4 Control](https://github.com/SliDeeN/MG4Control) by **Paul (SliDeeN)**, using the commands described for compatible camera apps. Rivela's code is our own.
- **Sentinel**: object recognition with [TensorFlow Lite](https://www.tensorflow.org/lite) and the EfficientDet-Lite2 model (MediaPipe) and SSD MobileNet v1, trained on COCO, all under the Apache 2.0 license. QR codes with [QR Code generator](https://www.nayuki.io/page/qr-code-generator-library) by Nayuki (MIT).
- **Fonts**: Exo 2, Chakra Petch and Orbitron, under the SIL Open Font License 1.1.
- The app neither contains nor uses images or text from the stock app: the top-view car, icons and warnings are our own. It only reads from the car the data it needs to work (cameras, gear, steering, sensors, calibration).
- MG, MG4 and SAIC are trademarks of their respective owners, mentioned only to indicate compatibility.

## Use of artificial intelligence
Parts of Rivela 360's code, documentation and graphics were developed with AI assistance (**Claude** by Anthropic). Design decisions, in-car testing and responsibility for the project remain with the developer.
