![I Will Never Let You Go](https://user-images.githubusercontent.com/449385/218269561-df28ea0b-da36-4e25-88f3-a3e389c040de.svg)

# I will never let you go

An interactive WebGL music video for "I Will Never Let You Go", a song by my band Brightly. It mashes up the video with your webcam.

Status: archived. Made in 2015, not maintained. This is the original source, and the tools it was built with (JSPM, Gulp, React 0.14 betas, Imgur uploads) have long since moved on. The version you can visit today is a static build I patched and noodled into working on modern devices, mobile included, by editing the already minified code. That Frankenstein's monster lives in [superhighfives/i-will-never-let-you-go](https://github.com/superhighfives/i-will-never-let-you-go), so this repo no longer matches what's deployed.

Live: https://iwillneverletyougo.wewerebrightly.com/

Write-up: https://medium.com/@superhighfives/making-a-music-video-f60757ceb4cf

It was also featured on [Awwwards](https://www.awwwards.com/sites/i-will-never-let-you-go).

![Screenshot from the video](https://user-images.githubusercontent.com/449385/218269633-a827eaf0-febc-463f-b351-95b73b96ed89.jpeg)

## Getting started

These steps are kept for reference. They describe how the project ran in 2015, and they're unlikely to work on a current setup.

First, install the dependencies and [JSPM](https://jspm.io/):

```shell
npm install
./node_modules/.bin/jspm install
```

## Imgur support

You'll need to add your own Imgur credentials to `credentials-imgur.js`. You can get the ID and secret from the [Imgur API](https://api.imgur.com/) by registering an application.

The album ID and hash are returned when you create an album, which you can do by running `gulp imgur:create`. You'll need to have added your ID and secret to `credentials-imgur.js` first.

```js
module.exports = {
  clientId: "",
  clientSecret: "",
  album: {
    id: "",
    hash: ""
  }
}
```

## Assets

You'll need the following media files:

```
src/media/loop.mp4
src/media/loop-square.mp4
src/media/video.mp4
src/media/video-square.mp4
```

These used to be downloadable from an Amazon S3 bucket, but that bucket is gone, so the videos aren't available from this repo anymore.

## Run it

Start the development server with `npm run dev` and open http://localhost:8888/.

## Build

Build to `dist` with `npm run build`. Host it wherever.

## Thanks

Thanks to [Glen Maddern](https://github.com/geelen/) for the advice, motivation, and endless ideas. Superhero.
