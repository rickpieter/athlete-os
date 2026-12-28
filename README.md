# Athlete OS

A lightweight, privacy-conscious personal training dashboard for running, cycling and strength training.

## Current prototype
- Weekly training calendar and editable sessions
- Training log with manual Garmin JSON import
- Front/back muscle map for recording training load, soreness and notes
- Recovery indicators from imported health data
- Progressive web app shell with offline caching of static assets only

## Privacy
This is a public, generic application template. Do not commit personal activity files, health data, credentials, API keys, or personal notes to this repository.

The current prototype processes imported JSON in the browser and stores it in that browser's local storage. It does not upload those records to a server. Local storage is tied to this browser/device and is not a secure vault; use a trusted personal device. The public source code can be viewed by anyone.

The service worker caches only static application files. It does not cache imported Garmin or health data.

## Status and limitations
This is an early prototype, not a fully hosted multi-user service. There is no account system, encrypted server-side database, or automatic Garmin connection in this public app. Garmin data must be imported manually. Never publish private Garmin exports in this repository.

## Run locally
Open `index.html` through a local static web server for full PWA/service-worker behavior.
