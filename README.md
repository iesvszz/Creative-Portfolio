# IESVSZ — Creative Portfolio

The portfolio of **Iesvs Immanuel**, creative experience developer, told as a book: a prologue, six chapters and an epilogue.

- **Prologue:** a scroll-scrubbed 60 fps hero that ends inside a wink
- **Chapter 01:** six letters, six skills, in a 3D gallery
- **Chapter 02:** the four rooms
- **Chapter 03:** selected work
- **Chapter 04:** the path through the park
- **Chapter 05:** pages from the sketchbook, under a live shader sky
- **Chapter 06:** the main character
- **Epilogue:** an editorial finale with an ink splash, a book of the work and a letter to tomorrow

## Run it locally

It is a single static page with no build step. Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` straight from disk also works in most browsers, but a local server is closer to how it runs online.

## Deploy

Any static host works. On GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Stack

Plain HTML, CSS and JavaScript, [three.js](https://threejs.org) r128 (from cdnjs), Lenis smooth scroll (inlined), raw WebGL for the sky, and Agrandir Grand for display type.
