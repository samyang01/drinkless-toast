# Drinkless Toast

A classy phone app for wedding guests who want to join a toast without an alcoholic drink. It shows a glass of champagne, wine, beer or a cocktail, and the liquid moves as you tilt the phone.

## Status

Step 2 of 4: twelve drinks, each in its own glass, built as a single web page in `web/index.html`.

- Sparkling: champagne (flute)
- Wine: white, rosé, red
- Beer, light to dark: pilsner, wheat beer, amber ale, stout (with foam heads)
- Cocktails: martini (olives), cosmopolitan (coupe, lime), old fashioned (rocks, big cube, orange peel), highball (ice, lemon, bubbles)

Tap "Change drink" to open the bar menu. The last choice is remembered.

- Live preview (open on your phone): https://samyang01.github.io/drinkless-toast/
- On iPhone, tap "Raise your glass" to allow motion access.
- On a computer, drag to tip the glass.
- Tip it until the drink reaches the rim to take a sip; set it upright and it refills.
- Tap the side of the phone (or tap the glass on screen) to hear a clink, pitched to the glass. The tap sensitivity is the `TAP` constant.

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
