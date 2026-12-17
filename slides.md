---
# try also 'default' to start simple
theme: tokyo-night-storm
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Minimales Gehäuse für Heltec v4 LoRa Geräte
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 10min
addons:
  - autofit
  - slidev-addon-qrcode
defaults:
  layout: auto-default
layout: cover
---

# Minimales Gehäuse für Heltec v4 LoRa Geräte

## Für NeonMesh (noch nicht released)

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

---
layout: auto-image 
autofit:
  alignment: top
  smallTiers: 2
image:
  position: right
  size: 40%
transition: fade-out
---

# Was sind diese Geräte? 

::image::
![v4](/images/v4.png)
::auto::
- Kleine Geräte zur Kommunikation
- Niedriger Frequenz (868Mhz)
- Geringe Bandbreite
- Hohe Reichweite ( max. 50km, max. gemessen in Augsburg 4,5km)
<br>
<br>
<div class="grid grid-cols-2 gap-8 pt-14 text-align-right">

[Mehr dazu](https://wiki.openlab-augsburg.de/de/Space/Dinge/Meshcore) 

<div class="my-qr">
    <QRCode
      :width="150"
      :height="150"
      data="https://wiki.openlab-augsburg.de/de/Space/Dinge/Meshcore"
      :dotsOptions="{ type: 'extra-rounded' }"
      :cornersSquareOptions="{ type: 'extra-rounded' }"
      :cornersDotOptions="{ type: 'dot' }"
    />   
</div>
</div>

---
transition: slide-up
---

# Vision 
::auto::
- Kleiner handlicher Aufsatz für das Smartphone
- so dünn wie möglich und nicht "im Weg"
- Schnell entfernbar
- Magsafe kompatibel
- Umklappbare große Antenne für besseren Empfang
- Einigermaßen stabil

---
image:
  size: 30%
---

# Umsetzung
1. Dokumentation von Heltec v4 lesen
2. v4 und Smartphone in Onshape nachmodellieren inklusive grobem Kabelverlauf
<div class="grid grid-cols-2 gap-4 m-4">
    <img src="/images/3.png" class="w-full max-h-30 object-contain" />
    <img src="/images/4.png" class="w-full max-h-30 object-contain" />
</div>

3. Case außenrum bauen
<div class="grid grid-cols-2 gap-4 m-4">
    <img src="/images/4.png" class="w-full max-h-30 object-contain" />
    <img src="/images/5.png" class="w-full max-h-30 object-contain" />
</div>

---
---

# Umsetzung
4. Magsafe kompatibel machen

  <img src="/images/8.png" class="max-h-30 object-contain" />
  
5. Antenne befestigen

  <img src="/images/2.png" class="max-h-30 object-contain" />
  
5. drucken
6. Fehler beheben und verbessern
7. Punkt 5 und 6 wiederholen bis heute

---
---

# Probleme
## Soooo viele...
- 3 Ebenen → Modular
<img src="/images/1.png" class="w-full max-h-30 object-contain" />

- Kabelmanagment?
<img src="/images/2.png" class="w-full max-h-30 object-contain" />

---
---
# Probleme
## Soooo viele...
- Wie Antenne befestigen?
<div class="grid grid-cols-3 gap-4 m-4">
    <img src="/images/2.png" class="w-full max-h-30 object-contain" />
    <img src="/images/11.png" class="w-full max-h-30 object-contain" />
    <img src="/images/12.png" class="w-full max-h-30 object-contain" />
</div>
- Wie Haken befestigen?
<div class="grid grid-cols-2 gap-4 m-4">
    <img src="/images/9.png" class="w-full max-h-30 object-contain" />
    <img src="/images/10.png" class="w-full max-h-30 object-contain" />
</div>

---
---
# Probleme
## Soooo viele...
- Wie schließe ich das Case?
<div class="grid grid-cols-2 gap-4 m-4">
    <img src="/images/6.png" class="w-full max-h-60 object-contain" />
    <img src="/images/13.png" class="w-full max-h-60 object-contain" />
</div>

---
layout: default
---

<div class="absolute inset-0">
  <ThreeViewer src="/models/Demo.glb" />
</div>

<h1 class="relative z-10 pointer-events-none">Demo</h1>
---
---
# TODO
- [ ]  Besseres Kabelmanagment
- [ ]  Magsafe für Hände optimieren und so klein wie möglich halten

### Erweiterungen

- [ ]  Wireless Tracker v2
    
<div class="grid grid-cols-2 gap-4 m-4">
    <img src="/images/trackerv2.png" class="w-full max-h-25 object-contain" />
</div>

- [ ]  RadioCore Framework Slot 

<div class="grid grid-cols-2 gap-4 m-4">
    <img src="/images/radiocore.png" class="w-full max-h-25 object-contain" />
    <img src="/images/framework.avif" class="w-full max-h-25 object-contain" />
</div>
---
---
# Links

<div class="grid grid-cols-3 gap-2 text-sm">

##### Präsentation 

[Link](https://y0ngg4n.github.io/Lorav4CaseSmallPresentation)

<div class="my-qr p-4">
    <QRCode
      :width="75"
      :height="75"
      data="https://y0ngg4n.github.io/Lorav4CaseSmallPresentation"
      :dotsOptions="{ type: 'extra-rounded' }"
      :cornersSquareOptions="{ type: 'extra-rounded' }"
      :cornersDotOptions="{ type: 'dot' }"
    />   
</div>
</div>

<div class="grid grid-cols-3 gap-2 text-sm">

##### Model 

[Link](https://cad.onshape.com/documents/5422794b4157d54d84bfa2e1/w/801f4944b839e13a2da518cb/e/84dd118ec6269176d68a4ffc?renderMode=0&uiState=6b233e0945cb3ff6fda27f64)


<div class="my-qr p-4">
    <QRCode
      :width="75"
      :height="75"
      data="https://y0ngg4n.github.io/Lorav4CaseSmallPresentation"
      :dotsOptions="{ type: 'extra-rounded' }"
      :cornersSquareOptions="{ type: 'extra-rounded' }"
      :cornersDotOptions="{ type: 'dot' }"
    />   
</div>
</div>

<div class="grid grid-cols-3 gap-2 text-sm">

##### 3D-Druck Stammtisch

[Link](https://openlab-augsburg.de/events/55bed426-443f-4e87-a6b7-28c3edd6da43_2026-12-17)

<div class="my-qr p-4">
    <QRCode
      :width="75"
      :height="75"
      data="https://www.openlab-augsburg.de/events/d73065f7-8177-4908-8d32-86f97562dbbf_2026-12-22"
      :dotsOptions="{ type: 'extra-rounded', roundSize: false }"
      :cornersSquareOptions="{ type: 'extra-rounded' }"
      :cornersDotOptions="{ type: 'dot' }"
    />   
</div>
</div>


<div class="grid grid-cols-3 gap-2 text-sm">

##### Datenfunk Stammtisch, heute 19 Uhr, Bäckergasse 32

[Link](https://www.openlab-augsburg.de/events/55bed426-443f-4e87-a6b7-28c3edd6da43_2026-12-17)

<div class="my-qr p-4">
    <QRCode
      :width="75"
      :height="75"
      data="https://openlab-augsburg.de/events/55bed426-443f-4e87-a6b7-28c3edd6da43_2026-12-17"
      :dotsOptions="{ type: 'extra-rounded', roundSize: false }"
      :cornersSquareOptions="{ type: 'extra-rounded' }"
      :cornersDotOptions="{ type: 'dot' }"
    />   
</div>
</div>
