# daveyoon.co

The portfolio site of Dave Yoon: agentic AI design engineer and product design leader. Designed and built by hand, no framework.

**Live:** https://daveyoon.co

## What's in it

- A type-led home page, four case studies (Agent Studio, Wedding Paige, Drift, Autobound), and an About page.
- An opt-in audio player for the day:on EP *SOMEDAY*, with an audio-reactive waveform drawn from a Web Audio `AnalyserNode` onto a canvas.
- A waveform motif that marks the transition from the work chapter into the music chapter: static until a track plays, reactive while it does.
- A palette pulled from real artifacts, not a default: terracotta from a shirt in the hero photo, gold and teal from the SOMEDAY cover.

## Stack

Plain HTML, CSS and JavaScript. Fraunces, Hanken Grotesk and JetBrains Mono via Google Fonts. Pages are generated from a small set of source templates and shipped as static files, so there is no runtime, no build step to serve, and nothing to keep patched.

## Structure

```
index.html            home
about.html            about + career timeline
agent-studio.html     case study
wedding-paige.html    case study
drift.html            case study
autobound.html        case study
css/site.css          one shared stylesheet
assets/               images and audio
resume.pdf            current resume
og.png, favicon.*     share image and icon
```

## Hosting

Served by GitHub Pages at the custom domain in `CNAME`.

© Dave Yoon. The music is © day:on.
