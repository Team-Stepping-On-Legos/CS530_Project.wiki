# Firebase Deployment


## Installing Firebase CLI locally  

$ npm install -g firebase-tools  
$ firebase login  
$ firebase init  

### for local testing
$ firebase serve --only hosting,functions

### for local debugging using emulators
$ firebase emulators:start --inspect-functions

## for remote Firebase deployment
$ firebase deploy --only hosting,functions