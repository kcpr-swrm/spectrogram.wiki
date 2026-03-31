
Building the project requires node.js / npm.

* git clone
* npm install
* npm run prod

1. Upload `spectrogram.js` from the `dist` folder and add it to the `index.html` page

  `<script src="[...]/spectrogram.js"></script>` will expose `Spectrogram` class as a variable in the global scope

2. Modify your `fullscreen-player.??????????.js` (gist)

* the first revision fixes `resize` event persisting after visualizer / fullscreen mode destruction

  it was producing some errors for me before that
* second revision fixes visualizer and audio effects no longer working

  after switching from radio to regular songs, or vice versa

both of those changes are not directly related to the spectrogram

* revision 3 is the integration plus a few changes / improvements I wanted

* revision 4 allows visualizer to start on 4-core devices

  one device I'm using for testing is a 10 year old laptop without a dedicated GPU

  and it mostly handles it just fine

***

The main DOM manipulations to the karaoke website occur here:

https://github.com/kcpr-swrm/spectrogram/blob/main/src/karaokeWebIntegration.js#L90

Currently, they are applied automatically.

Here's a few config options to try:

https://github.com/kcpr-swrm/spectrogram/blob/main/src/spectrogramRenderer.js#L66

The current default mesh density settings are quite conservative and work fine even on older devices.