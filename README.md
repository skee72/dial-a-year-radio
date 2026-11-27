# Dial-a-Year Radio

Pick a year from 1950 to 2025. The car radio changes to match the era, plays hits from that time, and a DJ comes on between songs with things that were happening that year. You don't pick the songs.

**Listen:** https://skee72.github.io/dial-a-year-radio/

## How it works

- The whole app is one file, `index.html`. There is nothing to install or build.
- Songs play through YouTube's own embedded player from artists' and labels' official uploads. The list is the `SONGS` array near the bottom of `index.html`.
- The DJ's facts are the `FACTS` list in the same file, read aloud by your browser's built-in voice.
- Call letters, DJ name and town are set under "Make it your station" and saved in your own browser.

## Make your own copy

Opening `index.html` straight from your computer will not play music: YouTube only plays on pages that have a web address (its error 153). To run your own copy, fork this repository and turn on GitHub Pages in the fork's settings, or put `index.html` on any web host.
