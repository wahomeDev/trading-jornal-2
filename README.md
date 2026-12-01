# Trading Journal
A static, offline-first trading journal (Journal, Analysis, Statistics). Plain HTML/CSS/JS, no build step, no external libraries.

## Put it online (GitHub Pages)
1. Create a repo and upload these files to the root.
2. Settings > Pages > Deploy from branch > `main` / root.
3. Open `https://<username>.github.io/<repo>/` once with internet. After that it works offline, and you can "Install" / "Add to Home Screen".

## Your data
Trades and screenshots are stored **on the device, in the browser** (IndexedDB). Nothing is uploaded anywhere.
Each device/browser has its own journal. Use **Export** often (JSON backup with images) and **Import** to move trades to another device.
