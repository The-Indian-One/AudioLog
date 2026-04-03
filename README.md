{
  "name": "audiolog",
  "version": "1.0.0",
  "description": "Headphone volume & time tracker",
  "main": "index.js",
  "scripts": {
    "build": "echo 'No build step needed — static HTML'",
    "cap:init": "npx cap init audiolog com.audiolog.app --web-dir src",
    "cap:add:ios": "npx cap add ios",
    "cap:add:android": "npx cap add android",
    "cap:sync": "npx cap sync",
    "cap:open:ios": "npx cap open ios",
    "cap:open:android": "npx cap open android"
  },
  "dependencies": {
    "@capacitor/core": "^6.0.0",
    "@capacitor/ios": "^6.0.0",
    "@capacitor/android": "^6.0.0",
    "@capacitor/app": "^6.0.0",
    "@capacitor/splash-screen": "^6.0.0",
    "@capacitor/status-bar": "^6.0.0"
  },
  "devDependencies": {
    "@capacitor/cli": "^6.0.0"
  }
}
