# Smart Calculator – All in One

## Run locally
1. Extract the ZIP.
2. Open `index.html` in Chrome/Edge. Basic calculator and local tools work immediately.
3. For installable PWA/offline caching, serve the folder over HTTPS or localhost (service workers do not work from `file://`).

## Free hosting / install
- Easiest: upload the three files to a GitHub repository and enable GitHub Pages (Settings → Pages → Deploy from branch).
- Or import the folder into StackBlitz / CodeSandbox and run it.
- Open the HTTPS site in Android Chrome → menu (⋮) → Add to Home screen / Install app.
- This is a PWA/web app, not a signed Android APK. To publish a native APK, wrap it with Capacitor and build with Android Studio; Google Play developer registration may have a fee.

## Features included
Normal + scientific expression calculator, history, favorites, copy, speech output, EMI, GST add/remove, discount, SIP estimate, profit/loss, salary breakdown, age, date difference, BMI screening, split bill, fuel, electricity estimate, marks percentage, length/weight/area/volume/temperature converter, live currency rate, voice input (browser support required), photo OCR (Tesseract.js loaded from CDN), Hindi/English labels, dark/light theme, PWA service worker.

## Limitations / accuracy
- No software can be guaranteed error-free on every device/browser. Test the deployed app.
- Voice recognition depends on browser/device support and may require internet/microphone permission.
- Photo OCR requires internet to load Tesseract.js and must be checked by the user before calculating.
- Currency requires internet and uses a public exchange-rate endpoint; rates are indicative, not guaranteed transaction rates.
- Electricity, SIP, EMI, BMI, and salary outputs are estimates. Actual financial terms, tax slabs, utility tariffs and health interpretation vary.
- This starter is a web/PWA project, not a native Android project.
