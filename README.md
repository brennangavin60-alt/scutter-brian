# Scutter Brian

A web app that plays my friend Rian shouting "Scutter Brian" on a timer, at random.

**Live:** https://scutter-brian.vercel.app

## The clip

The audio is Rian shouting "Scutter Brian" while the police were out searching for him in Salou. It's about two seconds long, trimmed and levelled from a phone video.

## What it does

- **Timer:** set a start delay, how often Rian rolls the dice, and the chance he says it each roll
- **Volume and speed:** volume goes up to 200%, and speed changes the pitch too
- **Presets:** Chill, Annoying (higher pitch), Spam, Ambush and Crazy. Presets are fixed; Custom lets you set every dial.
- **Crazy:** a new Rian every half second at max volume, overlapping
- **Rian ×10:** ten Rians at once
- **Voice options:** random voice every roll, backwards, echo
- **Flash:** "SCUTTER BRIAN!" pops up on screen each time he plays
- **Your own clip:** swap in any audio or video file
- **Spacebar:** plays it once

Settings are kept in your browser.

## Running it

It's one HTML file and one MP3, with no build step. Open `index.html` through any static server, or push to `main` and Vercel deploys it.

Made by Gavin Brennan.
