# Ayoub EL OMARI

Software developer. I mostly build video engines and web apps.

[Portfolio](https://www.ayoubelomari.online) · [LinkedIn](https://www.linkedin.com/in/ayoub-el-omari/) · [ayoubelomari463@gmail.com](mailto:ayoubelomari463@gmail.com)

## Rendr

A rendering engine that turns a JSON file into a video, built to make videos automatically at scale. Every frame is computed on its own, without needing the one before it, so a render can be split and run in parallel.

[![Rendr's browser edition drawing a video frame, with its player, live stats and composition JSON](https://raw.githubusercontent.com/ayoubElomari/Rendr-Web/main/docs/demo.jpg)](https://github.com/ayoubElomari/Rendr-Web)

I wrote v1, v2 and the browser edition by hand. v3 was built with the help of Claude: I made the design decisions, tested it and pushed on speed and correctness. On my machine (Ryzen 5 5600G, Docker, no graphics card), v3.1.0 renders its showcase video at 61 fps, for the whole render at default settings.

The current engine is private. Two earlier parts are open to read:

- [Rendr-Web](https://github.com/ayoubElomari/Rendr-Web), the browser edition. It draws any frame of a composition into a page and decodes video with WebCodecs.
- [Rendr v1.3.1](https://github.com/ayoubElomari/rendr-beta-v1.3.1), the first version, built on Puppeteer screenshots and FFmpeg, with a plugin system.

## Earlier projects

Smaller and older, most of them unfinished.

| Project | What it is | Built with |
|---|---|---|
| [Shorts Engine](https://github.com/ayoubElomari/shorts-engine) (2025) | Made short videos with Rendr and posted them to my own YouTube channels on its own | Python, YouTube API |
| [Creator Hive](https://github.com/ayoubElomari/Creator-Hive) (2025) | Phone web app to review, download and tick off a day's videos | React, Vite |
| [Bass](https://github.com/ayoubElomari/bass-music-app) (2024) | Music app with its own player, queue and playlists | React Native, Expo |
| [ASCII video](https://github.com/ayoubElomari/ascii-video) (2024) | Draws images and a webcam feed as text in the terminal | Python, OpenCV |
| [Reddit bot](https://github.com/ayoubElomari/reddit-posts-reading-bot) (2023) | Turns a post and a comment into a narrated video | Python, Selenium, MoviePy |
