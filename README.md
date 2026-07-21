# 🍕 Pizza Party

A little make-your-own-**vegan**-pizza game for Amy. Everything is plant-based — including the cheese.

**Live:** https://benjamin22-314.github.io/pizza/

## What you do

1. **🫓 Stretch the dough** — tap the dough ball to roll it flat, then pick thin / classic / thick crust.
2. **🥫 Spread the sauce** — swirl tomato, smoky BBQ, garlic-herb or basil pesto around with your finger (or "Cover it all").
3. **🧀 Vegan cheese** — rub your finger over the pizza to sprinkle vegan mozzarella, cheddar or parmesan. Or go "Extra cheesy!".
4. **🍍 Toppings** — 13 vegan toppings including **pineapple** and **black beans** (plus mushroom, capsicum, olives, tomato, sweetcorn, red onion, veggie pepperoni, broccoli, jalapeño, basil, and secret 🥨 pretzel bits — a nod to [Pretzel Party](https://benjamin22-314.github.io/pretzel/)). Undo and take-off buttons included.
5. **🔥 Bake** — watch the crust brown, the cheese melt and bubble, and the toppings toast in the oven.
6. **🍕 Slice** — swipe across the pizza to cut it (or tap "Cut into 8"), then save a photo.
7. **😋 Eat** — tap each slice to munch it. Eat them all for a big celebration and your pizza's name ("The Pineapple & Black Beans Supreme").

Other bits: 📷 photo gallery of every pizza baked (stored on the phone), a bake counter, WebAudio sound effects with a mute button, confetti, and toasts.

## Tech notes

- **Zero-dependency PWA**: one `index.html` with inline CSS/JS. No build step, no frameworks, no CDNs, no external fonts — works fully offline.
- **Installable**: `manifest.webmanifest` + service worker + PNG icons (192, 512, maskable 512, 180 apple-touch). The "Add to phone" button uses `beforeinstallprompt` on Android/desktop and shows Share → Add to Home Screen instructions on iOS.
- **All paths are relative** (`./…`) so it works from the GitHub Pages subpath.
- **Service worker** (`sw.js`) precaches the app shell and serves cache-first with a background refresh. The cache name is versioned (`pizza-v1`) — **bump it on every change** or installed phones will keep the old version.
- **Storage is on-device only**: pizza photos live in IndexedDB (`pizza-db`), settings in `localStorage`, and `navigator.storage.persist()` is requested on boot. No accounts, no sync, no backend — data is per-device and is lost if the app is uninstalled.
- **Mobile-first**: `100dvh` layout so buttons are always visible, `env(safe-area-inset-*)` padding, big touch targets, no horizontal scroll, no nested buttons (Safari), and delete needs a second confirming tap.
- Pizza art is drawn with plain Canvas 2D in a 1000×1000 logical space; icons were generated with a PowerShell System.Drawing script.
