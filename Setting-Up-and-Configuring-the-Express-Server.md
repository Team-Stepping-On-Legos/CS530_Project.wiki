# Configuring Environment Files

# Configuring End Points


# Configuring Google Calendar
## Relevant Resources
Node.Js quick start guide: https://developers.google.com/calendar/api/quickstart/nodejs

OAuth authentication: https://developers.google.com/calendar/api/guides/auth

Google Cloud Platform Console: https://console.cloud.google.com/home/

## Configuring Google Cloud Account

1. Click the hamburger, and go to APIs & Services

![Picture 0](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_0.png?raw=true)

2. Click “Enable APIs and Services”

![Picture 1](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_1.png?raw=true)

3. Search for “Google Calendar API” and select it

![Picture 2](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_2.png?raw=true)

4. Click on Manage

![Picture 3](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_3.png?raw=true)

5. Follow these instructions to create credentials to use: https://developers.google.com/calendar/api/guides/auth

  a. When completed, you should have a service account that is an email address. Make a note of that email.

![Picture 4](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_4.png?raw=true)

6. Click on the Client ID associated with the service account (in the example above, it’s “VS-desktop-credentials”

7. On the ID page, make note of the Client ID and Client secret, and copy it into the env.js file in the code

![Picture 5](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_5.png?raw=true)

![Picture 6](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_6.png?raw=true)

8. Next at the top, click “Download JSON”

  a. The JSON data from the downloaded file needs to be copied into the env.js file in either the productionCredentials, localCredentials, or both (depending on your set up)

![Picture 7](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_7.png?raw=true)

## Configuring Calendar

1. Create google account (or use your existing one)

2. View the settings of the calendar you wish to use

![Picture 8](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_8.png?raw=true)

3. Scroll down to “Share with specific people” and add the email address copied from the Google Console

![Picture 9](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/calendar_setup_9.png?raw=true)

Make sure the permission is set to “Make changes to events”.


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

# Build and Release
## Relevant Resources
https://expressjs.com/en/starter/hello-world.html

## Express Build/Run Process
Within the body of the project, launch profiles for VSCode along with the source code have been provided. This should allow you to build and run the application from the Debug panel within VSCode. If you are using another editor or using the command line, you may need different invocations to run the code. However, “npm app.js” from the project directory should launch the program.

![express_launch_0](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/express_launch_0.png?raw=true)

![express_launch_1](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/express_launch_1.png?raw=true)

