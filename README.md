# ✨ Happy New Year 2027 — Motion Card

Top-class cinematic New Year greeting maker built with **bang-motion** techniques
(kinetic typography, camera rig push-in, persistent living background + fireworks,
light-leak, parallax). MIT credit: [bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion).

## Features
- 6 golden poster designs (2027 Gold, Gold Velvet, Gold Tree, Golden Bokeh, Golden Stage, Emerald Gold)
- Gift tap → cinematic open: camera push-in + letter-by-letter "Happy New Year 2027" + confetti + fireworks + New Year chime + Replay
- Short link + WhatsApp / Telegram / Facebook / X share buttons
- Amazon affiliate gift buttons (IN `psempirestudi-21` / US `psempireusa-20` auto-detect)
- WhatsApp lead footer to `918829924189`

## Live
GitHub Pages: https://Psagar89.github.io/newyear-motion/

## Use
Enter friend name, your name, message or preset, pick poster → Generate → share magic link.

## 📷 Photo + 🎙️ Voice Wish (v2)
Creator panel me optional **Add photo** aur **Record voice (max 6s)** buttons hain.
Dono media browser me compress (photo ≤280px JPEG, voice 24kbps) hokar **gzip + base64url**
me `#m=...` URL fragment ke andar encode hote hain — **koi server/upload nahi, 100% private**.
Short link + fragment ke saath WhatsApp/Telegram par share hota hai; receiver gift tap karte hi
photo background ban jata hai aur voice wish auto-play hoti hai ( replay ke liye gold voice bar ).
`node test_ny_media.js` → 4/4 PASS (gzip round-trip + fallback).
