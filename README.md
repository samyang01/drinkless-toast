# Drinkless Toast

A classy phone app for wedding guests who want to join a toast without an alcoholic drink. It shows a glass of champagne, wine, beer or a cocktail, and the liquid moves as you tilt the phone.

## Status

Step 1 of 4: a tilting champagne prototype, built as a single web page in `web/index.html`.

- Live preview (open on your phone): https://samyang01.github.io/drinkless-toast/
- On iPhone, tap "Raise your glass" to allow motion access.
- On a computer, drag to tip the glass.
- Tip it until the champagne reaches the rim to take a sip; set it upright and it refills.

## Plan

1. Tilting champagne prototype (web page)
2. All four drinks and a drink picker, with a classy look
3. Wrap in Capacitor (iOS and Android) and finish: name, icon, splash, privacy policy
4. Publish to the App Store and Google Play

## How the liquid works

- The phone's orientation gives the direction of gravity on the screen.
- The surface swings toward level on a damped spring, which creates the slosh.
- For each angle, the surface height is solved so the amount of champagne in the glass stays the same.
- A small wave simulation along the surface adds ripples, and bubbles rise against gravity and pop at the surface.

Every push to `main` redeploys the preview through GitHub Pages.
