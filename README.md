# CodeAlpha_Fitness_Tracker_App

Fitness Tracker

A lightweight web app for logging steps, workouts and calories. One HTML file, no build step, with optional Firebase accounts.

Contents
Features
Built with
Run locally
How to use
Set up Firebase
Deploy
Project structure
How it works
Data and privacy
Troubleshooting
Limitations
Possible improvements
Contributing
Features
Today's steps, workout minutes and calories at a glance
Daily step goal with a progress bar
7-day chart for each measure
Activity history (latest 30 entries) with delete
Light and dark mode, mobile friendly
Optional email sign-in, password reset and cloud sync
Built with

HTML, CSS, JavaScript, Firebase Authentication and Cloud Firestore.

Run locally
Clone or download this repository.
Open public/index.html in your browser, or use the Live Server extension in VS Code.

Without Firebase settings, entries are saved in your browser only.

How to use
Pick a date and an activity (Walk, Run, Cycling, Strength, Yoga, Swim, Steps only or Other).
Enter at least one of steps, workout minutes or calories burned.
Select Save activity. Today's totals, the chart and the history update.
Use the tabs above the chart to switch between steps, minutes and calories.
Change the daily step goal (minimum 1,000, default 8,000) to suit you.
To remove an entry, select Delete, then Confirm delete.
Set up Firebase (optional)
Create a project in the Firebase console.
Add a Web app and copy its config.
Replace the const config={...} line in public/index.html.
Under Authentication > Sign-in method, enable Email/Password.
Create a Firestore database in production mode.
Deploy

Requires Node.js and a completed Firebase setup.

bash
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy
Project structure
.
├── public/
│   └── index.html      # The app
├── firestore.rules     # Database access rules
├── firebase.json       # Firebase settings
└── README.md
How it works

The whole app lives in public/index.html: HTML for the layout, CSS for styling and light and dark themes, and plain JavaScript for the logic. The chart is drawn as SVG, without a chart library.

The app picks one of two storage modes when it loads:

Mode	When	Where data is kept
Browser only	Firebase is not configured or did not load	localStorage
Account	Firebase is configured and you are signed in	Cloud Firestore

In account mode, the step goal is stored at users/{userId} and entries at users/{userId}/entries/{entryId}. Changes are picked up live across open devices.

Each entry looks like this:

json
{
  "id": "e1798534800000",
  "at": 1798534800000,
  "date": "2026-12-29",
  "type": "Walk",
  "steps": 5000,
  "minutes": 45,
  "calories": 220
}

Data and privacy

The included Firestore rules let each signed-in user read and write only their own data. Deploy them before inviting users.

The Firebase web config identifies your project and is not a password. Access is controlled by the security rules. Never commit service account keys.

Troubleshooting
Problem	What to try
No sign-in box	Replace the placeholder config and check your internet connection
"Operation not allowed"	Enable Email/Password sign-in in Firebase
"Missing or insufficient permissions"	Deploy or publish firestore.rules
Entries disappear	In browser-only mode, clearing site data removes them


Limitations
Entries saved in browser-only mode are not moved into an account.
Entries can be deleted but not edited.
Calories are entered by hand, not calculated.
There is no automatic step tracking from phones or wearables..


Possible improvements
Edit existing entries
Export history as CSV
Move browser-only entries into an account
Monthly view and streaks
Offline support

Contributing
Fork the repository.
Create a branch for your change.
Test it in browser-only mode and, if it touches accounts, with your own Firebase project.
Open a pull request describing what change
