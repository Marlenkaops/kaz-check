# Kaz-Check iPhone app

The iPhone app packages the existing quiz with Capacitor. Its HTML, icon, and
offline files are copied into the app, so the quiz does not need a connection
after installation. The results action plan and its checkmarks are saved only
on the user's device, so the plan remains available after closing the app. The
website also saves its app page for offline visits after it has been opened
once online.

## Run on an iPhone

You need a Mac with the full Xcode app installed, Node.js, and an iPhone.

1. Run `npm install`.
2. On the first setup, run `npm run ios:add`.
3. Whenever the web app changes, run `npm run ios:sync`.
4. Run `npm run ios:open`, choose your iPhone in Xcode, set your Apple
   developer team under Signing & Capabilities, then press Run.

The bundle identifier in `capacitor.config.json` is a starting value. Choose
an identifier unique to your Apple developer account before publishing.

App Store submission still needs an Apple developer account, final app
screenshots and listing details, and review of the dental-risk questions and
claims by a qualified professional.
