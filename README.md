# Hair AI — starter app

This is the first working foundation for your personal Hair AI app.

## What works now
- Mobile-first app interface
- Upload multiple photos of yourself
- Upload haircut inspiration photos
- Store photos locally in this browser using IndexedDB
- Save hair texture, density, color, and notes locally
- Remove uploaded photos
- Basic installable PWA shell

## Privacy
This starter does not send your photos to a server. Photos are stored in the browser's local IndexedDB on the device/browser where you add them. They are not automatically synced to your other devices. Clearing website data or browser storage can delete them. Do not use a shared device profile.

The next AI features (hair analysis and realistic hairstyle image generation) are not connected yet. Those require a secure backend and an AI provider/API configuration. We should not put secret API keys in the browser app.

## Run on your Mac
1. Unzip the downloaded project.
2. Open Terminal.
3. Use `cd` followed by a space, then drag the unzipped `hair_ai_starter` folder into Terminal and press Return.
4. Run: `python3 -m http.server 8000`
5. On your Mac, open `http://localhost:8000` in Safari.

For iPhone testing and Home Screen installation, the app must be hosted on an HTTPS address. `localhost` on your Mac is not automatically accessible from your iPhone. We can set up private HTTPS hosting in a later step.

## Next development milestone
Connect a secure server-side AI workflow for:
- hair and face analysis
- adapting uploaded haircut references to your own appearance
- photorealistic hairstyle try-ons
- barber-ready multi-angle reference sheets

Before sending any photo to an AI service, the app should clearly explain what will be transmitted and request your action.
