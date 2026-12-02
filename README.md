# Clink: Virtual Toast

(Working title was Drinkless Toast.)

A classy phone app for wedding guests who want to join a toast without an alcoholic drink. It shows a glass of champagne, wine, beer or a cocktail, and the liquid moves as you tilt the phone.

## Status

Step 3 of 4: wrapping for the App Store and Google Play. The app is a single web page in `web/index.html`, packaged with Capacitor.

- Sparkling: champagne (flute)
- Wine: white, rosé, red
- Beer, light to dark: pilsner, wheat beer, amber ale, stout (with foam heads)
- Cocktails: martini (olives), cosmopolitan (coupe, backlit lemon wheel), old fashioned (rocks, big cube, half orange wheel), highball (ice, floating lime wedge, bubbles)

Champagne is free. A one-time "Open bar" purchase ($0.99, RevenueCat entitlement `open_bar`) unlocks the rest. On the web preview, the Open bar button unlocks for testing without a purchase.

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

## Native app (Capacitor)

- App ID `app.trackerinsights.clink`, display name "Clink". Config in `capacitor.config.json`; `webDir` is `web`.
- Plugins: RevenueCat (`@revenuecat/purchases-capacitor`) and keep-awake. The page reaches them through `window.Capacitor`, so there is no bundler.
- RevenueCat public SDK keys go in `RC_KEYS` near the top of the script in `web/index.html`.
- iOS: portrait only, iPhone only, motion permission text in `Info.plist`, and the clink plays even with the silent switch on (`AppDelegate.swift`). Uses Swift Package Manager, no CocoaPods.
- Android: portrait only.
- Icon and splash sources are in `assets/` (the SVG/HTML originals in `assets/source/`). Regenerate with `npm run assets`.
- Privacy policy: `web/privacy.html`, published at https://samyang01.github.io/drinkless-toast/privacy.html

Build on the Mac:

```
npm install
npm run ios       # syncs web/ and opens Xcode
npm run android   # syncs web/ and opens Android Studio
```

After any change to `web/`, run `npx cap sync` before building.
