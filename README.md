# Cube scan solver

Phone के camera से 3x3 cube की छहों sides scan करो और 3D में एक-एक step देखकर उसे सुलझाओ।

**Live:** https://rishi-g.github.io/cube-scan-solver/

## Features

- Live camera से अपने आप scan, या हर side की photo से
- घूमते 3D तीर, जो बताते हैं cube या layer किस तरफ़ घुमानी है
- हर side को photo से मिलाकर ठीक करने की screen
- ग़लत क्रम में या टेढ़ी scan हुई sides का अपने आप सुधार
- Hands-free mode, हिंदी आवाज़ के साथ (phone में हिंदी आवाज़ हो तो)
- Instagram जैसे in-app browser में भी चलता है: photo से scan, या एक tap में Chrome
- Home screen पर install होता है और offline भी चलता है

Scan की photos phone में ही रहती हैं, किसी server पर नहीं जातीं।

## चलाना

कोई build step नहीं है।

```sh
python3 -m http.server 8000
```

फिर `http://localhost:8000` खोलो। Camera के लिए HTTPS या localhost ज़रूरी है।

## Files

- `index.html`: पूरा app (UI, रंग पहचानना, 3D cube, solver)
- `sw.js`, `manifest.webmanifest`: install और offline
- Solver: [cubejs](https://github.com/ldez/cubejs) 1.3.2, MIT License, `THIRD_PARTY_LICENSE_cubejs.txt` देखो
