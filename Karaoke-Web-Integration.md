
Building the project requires node.js / npm.

* git clone
* npm install
* npm run prod

1. Upload `spectrogram.js` from the `dist` folder and add it to the `index.html` page

  `<script src="[...]/spectrogram.js"></script>` will expose `Spectrogram` class as a variable in the global scope

2. Modify your `fullscreen-player.??????????.js` (gist)

***

The main DOM manipulations to the karaoke website occur here:

https://github.com/kcpr-swrm/spectrogram/blob/main/src/karaokeWebIntegration.js#L90

Currently, they are applied automatically.