Setup:
* Npx create-react-app NAME
* Create as PWA default:
    * npx create-react-app my-app --template cra-template-pwa

* Firebase
    * Create new project
    * Project setting -> check Also set up Firebase Hosting
    * Sudo npm install -g firebase-tools
    *  Firebase login, deploy steps after the site is built
    * Continue to console -> look at Config
    * Npm start
    * App Component -> React hooks
* Material-ui
    * npm install @material-ui/core

Connect to firebase
* Create a firebase file
    * Paste firebaseConfig
    * initializeApp
* Cloud Firestore
    * Start in test mode
* Database
    * Collection: is like an array -> add Collection
* App Component
    * Import db from firebase file
    * Store inside a useEffect hook
- Even though you don’t have the collection, the addTodo will do it for you

Deploy with firebase (Hosting)
* Firebase login
* Firebase init
    * Hosting: Configure files for Firebase Hosting/Configure and deploy Firebase Hosting sites
    * Use existing project -> select project name
    * What do you want to use as your public directory? build
    * Single-Page App? Y
* Npm run build (wait for info to pop up & generated a build folder)
* Firebase deploy (go to the folder automatically and deploy it)
    * Get the live link:
    * Hosting URL: https://capstone-fooddeeds.web.app/

Hosting (updates after deployment)
* Npm run build && firebase deploy
* OR setting in package.json ‘scripts’
    * "deploy": "npm run build && firebase deploy"
