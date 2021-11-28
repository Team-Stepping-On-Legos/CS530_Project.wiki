# Configuring Environment Files

# Configuring End Points

# Configuring Google Calendar


# PLACE HOLDER [DELETE AFTER INTEGRATION OF INFO INTO THE WIKI]

### Installation

required packages:

cd functions
npm install mongodb express mocha chai moment moment-timezone request googleapis@39 date-fns axios --save
npm install -D nodemon

### log out and log back in with new account if previously initialized the project with another

$ firebase logout
$ firebase login

### Firebase init, use legos gmail account

$ npm install -g firebase-tools

$ firebase init hosting

$ firebase init functions

### for local testing

$ firebase serve --only hosting,functions

### for production deployment

$ firebase deploy --only hosting,functions

### for local debugging using emulators

$ firebase emulators:start --inspect-functions

### runs all unit tests

$ npm test  
$ npm run dev

### google calendar notes

https://developers.google.com/calendar/api/quickstart/nodejs

https://developers.google.com/calendar/api/guides/auth

https://console.cloud.google.com/apis/api/calendar-json.googleapis.com/credentials?authuser=2&project=poised-resource-327222

https://console.cloud.google.com/apis/credentials/consent?authuser=2&project=poised-resource-327222




