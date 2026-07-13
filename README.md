# Altos del María — Medical Emergency App (Demo)

A clickable demo of the community medical emergency app for Altos del María. It is a single self-contained web page: no accounts, no server, no data is saved anywhere. Everything runs in the phone's browser.

## What it shows

- **Resident view:** the one-button `EMERGENCIA MÉDICA` home screen, the 5-second cancel countdown, the "help is on the way" confirmation, and the "My info" profile setup with the Panama Law 81 consent box.
- **Coordinator view:** what the area coordinator sees when a resident presses the button, the location pin, the medical profile, and the "I'm responding" action.
- **Language toggle:** English and Spanish, top right.

Use the buttons under the phone to switch between the resident and coordinator views. Tap the red button to try the emergency flow.

## How to host it on GitHub Pages (account: mippy1974)

Your finished demo link will be:

**https://mippy1974.github.io/altos-emergency-demo/**

### Steps

1. Sign in to GitHub as `mippy1974` (github.com). If you do not have an account yet, click **Sign up** first. It is free.
2. Click the **+** in the top-right corner, then **New repository**.
3. Repository name: `altos-emergency-demo`. Leave it **Public**. Check **Add a README file**. Click **Create repository**.
4. On the repo page, click **Add file → Upload files**.
5. Drag `index.html` (from this unzipped folder) into the upload area. Scroll down and click **Commit changes**.
6. Click **Settings** (top menu), then **Pages** (left sidebar).
7. Under "Build and deployment", set **Source** to **Deploy from a branch**.
8. Set **Branch** to **main**, folder **/ (root)**, then click **Save**.
9. Wait about a minute and refresh. GitHub shows your link: `https://mippy1974.github.io/altos-emergency-demo/`.
10. Open it to check it loads, then share that link with the group. It works on any phone or computer.

Tip: the first time, the link can take a couple of minutes to go live. If you see a "404" at first, wait a bit and refresh.

## Notes

- This is a demo of the design and flow, not the working app. Pressing the button does not actually alert anyone.
- No real personal or medical data should be entered. The fields are filled with a sample resident (Elena Vargas) for illustration.
- To change the sample resident, the app name, or any wording, edit the text inside `index.html`.
