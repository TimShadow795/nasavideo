# Nasa Video Generator

Remake any video out of space pictures. Upload a clip, and each frame is rebuilt as a mosaic of images from the NASA Image and Video Library.

## Features

- Loads pictures from NASA's public image library, or use your own
- Matches each tile by color and shape
- Adjustable detail, from 1 to 64 pictures across each frame
- Keeps the original audio
- Stop at any time and download the result
- Runs entirely in your browser. Your video is not uploaded anywhere

## How to use

1. Open `timshadow795.github.io/nasavideo` in a recent version of Chrome, with an internet connection.
2. Click **Load NASA pictures**, or add your own.
3. Choose your video.
4. Pick how many pictures go across each frame.
5. Click **Make my space video**.
6. When it finishes, click **Download video**.

## Tips

- Start with a clip of 10 to 30 seconds.
- Use fewer pictures across for faster matching, or more for extra detail.
- Keep the tab open and visible while it records. Recording takes as long as the video itself.

## How it works

Each picture and each video tile is reduced to a 4×4 grid of colors. For every tile, the closest picture is chosen, with a penalty for repeats. Tiles that barely change between frames keep their picture, which saves time and reduces flicker.

## Run it online

In your repository, go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.

## Credits and disclaimer

Images come from the [NASA Image and Video Library](https://images.nasa.gov). This project is not affiliated with or endorsed by NASA. Some images in the library belong to third parties, so check the [NASA media usage guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/) before sharing videos, especially commercially.
