[Image blocked: Akash Babu's Morphe Patches logo]

👋🧩 Akash Babu's Morphe Patches

Image not available Image not available Image not available Image not available Image not available


My personal collection of patches for Morphe, for a small set of apps I use.

Based on Doom's Morphe Patches by rushiranpise (GPLv3). Changes: trimmed to the apps below, 1Tap Cleaner Turbo mode fix, Crashlytics collection disabled.

Hindi version of this README: jump to the Hindi section

Contents
How to use these patches
Apps covered
Patches list
How to update / add a new patch
FAQ
Disclaimer
Credits
License
हिंदी
How to use these patches
Click here to add these patches to Morphe: https://morphe.software/add-source?github=akastem23-cmyk/morphe-patches

Or manually add this repository URL as a patch source in Morphe: https://github.com/akastem23-cmyk/morphe-patches

Only one source should provide a patch for an app at a time — if you also use another source (e.g. hxreborn's), do not enable the same patch from two sources together.

Apps covered



App	Package
1Tap Cleaner	com.a0soft.gphone.acc.free
AccuWeather	com.accuweather.android
AdGuard	com.adguard.android
AmoledPix	com.androholic.amoledpix
Amazon Shopping	com.amazon.mShop.android.shopping
Amazon India	in.amazon.mShop.android.shopping
Server Auditor	com.server.auditor.ssh.client
Telegram	org.telegram.messenger
Canva	com.canva.editor
PLAYit	com.playit.videoplayer
Proton VPN	ch.protonvpn.android
🩹 Patches list
How to update / add a new patch
The patches list above is generated automatically on every release — do not edit it by hand.

Edit or add a patch under patches/src/main/kotlin/app/template/patches/<app>/.
Commit with a conventional message, e.g. fix(accpro): ... or feat(accpro): ....
Push, then run Actions → Release → Run workflow (branch main).
The workflow builds patches-<version>.mpp and regenerates the patches list in this README.
Morphe picks up the new release from this repository as the patch source.
FAQ
How do I use this?
Add the source in Morphe (link above), pick an app, choose the patch and patch the APK.

What APK version or format should I use?
Use the exact version the patch lists as supported; for 1Tap Cleaner that is 5.22 (APKM).

Why does a patched app ask to update or fail signature checks?
A patched APK is re-signed, so the original signature no longer matches. Use the source's "Disable Play Store updates" universal patch if you want to keep the patched build.

A patch broke after an app update
Open an issue with the app name, app version and the patch source release used.

Disclaimer
Patches are provided as-is, for personal use, without any warranty. Use them at your own risk and test before relying on them.

❤️ Credits
Original patches: rushiranpise / Doom's Morphe Patches (GPLv3)
Modifications: Akash Babu
📜 License
GPLv3 — see LICENSE [blocked].

🇮🇳 हिंदी
यह मेरा अपना Morphe patch collection है, उन कुछ apps के लिए जो मैं इस्तेमाल करता हूँ।

यह repo Doom's Morphe Patches (GPLv3) पर आधारित है — कुछ apps रखे गए हैं, 1Tap Cleaner का Turbo mode fix और Crashlytics collection band किया गया है।

इन patches को कैसे इस्तेमाल करें
Morphe में इन patches को जोड़ने के लिए यह link खोलो: https://morphe.software/add-source?github=akastem23-cmyk/morphe-patches

या Morphe में Add source से यह URL डालो: https://github.com/akastem23-cmyk/morphe-patches

एक app का patch एक ही source से on करो — अगर कोई दूसरा source भी है (जैसे hxreborn का), तो एक ही patch दोनों जगह से एक साथ enable मत करो।

कौन से apps हैं
1Tap Cleaner, AccuWeather, AdGuard, AmoledPix, Amazon Shopping, Amazon India, Server Auditor, Telegram, Canva, PLAYit, Proton VPN — पूरी package list ऊपर वाली table में है।

Patch list
Patch list ऊपर English section में है — वह हर release पर अपने आप बनती है, उसे हाथ से मत बदलो।

नया patch कैसे जोड़ें या update कैसे करें
patches/src/main/kotlin/app/template/patches/<app>/ में code बदलो या नया folder बनाओ।
fix(...) या feat(...) वाले message से commit करो।
Push करके GitHub → Actions → Release → Run workflow चलाओ।
Workflow patches-<version>.mpp बनाता है और README की patch list अपने आप update हो जाती है।
Morphe नया release अपने आप इस repo से ले लेता है।
सवाल-जवाब
इसे इस्तेमाल कैसे करें?
Morphe में source add करो, app चुनो, patch select करो और APK patch करो।

कौन सा APK version या format चाहिए?
वही version जो patch में supported लिखा है; 1Tap Cleaner के लिए 5.22 (APKM)।

Patched app update माँगे या signature fail हो?
Patched APK दोबारा sign होता है, इसलिए original signature मेल नहीं खाता। चाहो तो source का "Disable Play Store updates" universal patch on कर लो।

App update के बाद patch टूट गया
Issue खोलो — app का नाम, version और इस्तेमाल किया patch source release लिखो।

अस्वीकरण
ये patches जैसे हैं वैसे दिए गए हैं — personal use के लिए, कोई warranty नहीं। अपने जोखिम पर इस्तेमाल करो।

श्रेय
Original patches: rushiranpise / Doom's Morphe Patches (GPLv3)
बदलाव: Akash Babu
लाइसेंस
GPLv3 — देखो LICENSE [blocked]।
