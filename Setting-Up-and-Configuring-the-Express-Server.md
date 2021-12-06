# Setting up NodeJS and Express
NodeJS and Express are industry standard packages used for setting up a server. Help regarding the basics of NodeJS and Express can be found at https://expressjs.com/en/starter/hello-world.html and numerous other resources.

The process of setting up an express server will entail following the steps listed in the help document above using a valid configuration of this project pulling the dependent packages by using the 'npm install' command.

# Configuring Environment Files
In order for the project function as intended, the project must to conform to the contract required by the Express framework. What this entails is that a 'env.js' is provided in the topmost directory of the project and that the contents of the file conform to the expected format. Due to the sensitive nature of this file it has been kept kept out of source control and so if the file is updated, it will need to be manually distributed.

In the case a new 'env.js' is required, the contents of the 'env.js' file should conform to the format shown below, where all 'XXXXXXXXXXXXXX' values have been replaced by the appropriate values for your project. Please also note that the below template is pointed to localhost on port 5001, so depending on your needs it may be pertinent to change these values as well. 

```
const env = {};

env.runtime = {
   node: (typeof process === 'object' && typeof require === 'function'),
   service: (typeof importScripts === 'function'),
   browser: (typeof window === 'object'),
};

env.hostAddress = 'http://localhost';
env.httpPort = 5001;

// users have to update everything below with their own values
env.remoteWebHooksAddress = 'https://XXXXXXXXXXXXXX';
env.mongoDbPassword = 'XXXXXXXXXXXXXX';
env.databaseName = 'cs530';
env.mongoDbConnectionString = `mongodb+srv://app:${env.mongoDbPassword}@cluster0.akayx.mongodb.net/${env.databaseName}?retryWrites=true&w=majority`;

env.firebaseMessageEndpoint = 'https://fcm.googleapis.com/fcm/send';
env.firebaseMessagePrivateKey = 'XXXXXXXXXXXXXX';
env.googleCalendarPushNotificationsEmail = "XXXXXXXXXXXXXX@gmail.com";
env.googleCalendarPushNotificationsWatchUrl = "https://www.googleapis.com/calendar/v3/calendars/" + env.googleCalendarPushNotificationsEmail + "/events/watch";

env.googleAcctClientID = "XXXXXXXXXXXXXX";
env.googleAcctClientSecret = "XXXXXXXXXXXXXX";
env.googleAcctApiKey = "XXXXXXXXXXXXXX";

env.googleCalendar = {
   clientId: 'XXXXXXXXXXXXXX',
   clientSecret: 'XXXXXXXXXXXXXX',
   calendarId: 'XXXXXXXXXXXXXX',
   productionCredentials: {

       "installed": {
           "client_id": "XXXXXXXXXXXXXX",
           "project_id": "XXXXXXXXXXXXXX",
           "auth_uri": "https://accounts.google.com/o/oauth2/auth",
           "token_uri": "https://oauth2.googleapis.com/token",
           "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
           "client_secret": "XXXXXXXXXXXXXX",
           "redirect_uris":[
               "https://XXXXXXXXXXXXXX/calendar/token/set",
               "http://localhost:5001"
           ]
       }
   },

   localCredentials: {
       "installed": {
           "client_id": "XXXXXXXXXXXXXX",
           "project_id": "XXXXXXXXXXXXXX",
           "auth_uri": "https://accounts.google.com/o/oauth2/auth",
           "token_uri": "https://oauth2.googleapis.com/token",
           "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
           "client_secret": "XXXXXXXXXXXXXX",
           "redirect_uris":[
               "https://XXXXXXXXXXXXXX/calendar/token/set",
               "http://localhost:5001"
           ]
       }
   },
};

env.googleCalendar.getCredentials = function () {
   const runningRemotely = process.env.GCLOUD_PROJECT;
   return runningRemotely ? this.productionCredentials : this.localCredentials;
};

module.exports = env;
```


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

6. Click on the Client ID associated with the service account (in the example above, it’s “Voluntary Spam Calendar App”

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

# Express Build/Run Process
Within the body of the project, launch profiles for VSCode along with the source code have been provided. This should allow you to build and run the application from the Debug panel within VSCode. If you are using another editor or using the command line, you may need different invocations to run the code. However, “npm app.js” from the project directory should launch the program.

![express_launch_0](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/express_launch_0.png?raw=true)

![express_launch_1](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/express_launch_1.png?raw=true)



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