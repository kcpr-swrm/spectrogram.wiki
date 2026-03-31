
1. Add `spectrogram.js` to the `index.html` page

  `<script src="[...]/spectrogram.js"></script>` will expose `Spectrogram` class as a variable in the global scope

2. Modify your `fullscreen-player.??????????.js`

***

The main DOM manipulations to the karaoke website occur here:

https://github.com/kcpr-swrm/spectrogram/blob/main/src/karaokeWebIntegration.js#L90

Currently, they are applied automatically.