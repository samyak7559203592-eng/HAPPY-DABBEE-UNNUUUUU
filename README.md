# Happy Birthday, Unna 💗

A mobile-friendly birthday surprise page. The candle page can detect a sustained blow through the device microphone and turn the flame off. A tap-to-blow button is included as a fallback.

## Run locally

Open `index.html` in a browser. The microphone feature may not work from a local `file://` URL because browsers restrict microphone access to secure contexts.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` and `README.md` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Open the published `https://<username>.github.io/<repository>/` link in Chrome or Safari.
7. When prompted, allow microphone access.

## Microphone notes

- Microphone access requires HTTPS (GitHub Pages provides HTTPS) and explicit browser permission.
- Open the published link directly in Chrome/Safari, not inside Instagram/WhatsApp or another in-app browser.
- Keep the page open on the candle screen, tap **Blow into the mic**, stay quiet briefly while it calibrates, then blow steadily towards the phone's microphone.
- Microphone sensitivity varies by phone, case, browser, and room noise. The **Tap to blow it out** button remains available if the mic is unavailable or does not detect the blow.
- The page does not upload or store microphone audio; it analyses the live audio level in the browser and stops the microphone when the candle goes out or you leave the screen.
