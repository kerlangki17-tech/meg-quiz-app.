# MEG QUIZ APP

A simple responsive quiz app built with HTML, CSS and JavaScript. It can run in a browser and can be packaged as an Android app using Capacitor.

## 1. Run on your computer
1. Extract the ZIP file.
2. Open the `meg_quiz_app` folder.
3. Double-click `index.html` to open it in Chrome, Edge or Firefox.
4. Select a category and start the quiz.

## 2. Edit or add questions
Open `questions.js` in Notepad or VS Code. Each question has:
- `category`: category name shown in the app
- `question`: the question text
- `options`: four answer choices
- `answer`: the correct option (must match an option exactly)
- `explanation`: explanation shown after answering

Copy a complete question object, paste it inside the `QUIZ_QUESTIONS` array, and edit the text. Save the file and refresh the browser.

Example:
```js
{
  category: "Meghalaya History",
  question: "Write your question here?",
  options: ["Option A", "Option B", "Option C", "Option D"],
  answer: "Option B",
  explanation: "Write a short explanation here."
}
```

## 3. Make an Android app with Capacitor
You need a computer with Node.js LTS, npm and Android Studio installed.

1. Install Node.js LTS from https://nodejs.org/
2. Install Android Studio from https://developer.android.com/studio
3. Open Command Prompt / Terminal in this project folder.
4. Run these commands:

```bash
npm init -y
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli
npx cap init "MEG QUIZ APP" "com.megquiz.app" --web-dir .
npx cap add android
npx cap sync android
npx cap open android
```

5. Android Studio opens the Android project. Wait for Gradle sync to finish.
6. Connect an Android phone with USB debugging enabled, or use an emulator, then press Run to test.
7. For a Play Store release, in Android Studio choose **Build > Generate Signed Bundle / APK > Android App Bundle**.
8. Create and safely store a signing key (keystore). Build a signed `.aab` file.

If you edit `index.html`, `style.css`, `app.js` or `questions.js` after creating the Android project, run this again from the project folder:

```bash
npx cap sync android
```

Then rebuild the signed Android App Bundle in Android Studio.

## 4. Publish on Google Play
1. Create a Google Play Console developer account at https://play.google.com/console/ and complete identity verification. Google charges a one-time registration fee; check the current amount shown during signup.
2. In Play Console, create an app named **MEG QUIZ APP**.
3. Complete the store listing: app description, app icon, screenshots, category, contact details and required declarations.
4. Complete the Data safety and content-rating forms accurately. This starter app does not include login or analytics, but review the final app and any libraries you add.
5. Upload the signed `.aab` to a testing track first. Follow any testing requirements shown in your Play Console account.
6. Fix issues reported by Play Console, then apply for production release.
7. Google reviews the app. It becomes publicly searchable on Play Store only after approval and rollout.

**Important:** The app name is a display name, not a guarantee that the name is available. Search Play Console before publishing. You must own or have permission to use all questions, images, logos and other content you submit.
