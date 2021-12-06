# Configuration
## Preface
Since the project involves the use of push notifications, several additional considerations must be made to enable this feature for IOS. Additional information on how this can be done can be found at https://github.com/Team-Stepping-On-Legos/CS530_Project/wiki/Additional-Considerations-for-IOS.

Additional information/documentation for the mobile application API can be found at https://team-stepping-on-legos.github.io/CS530_Project_Mobile/

## Configuring the Mobile Application
### Configuring Endpoints
Due to the fact that the Mobile Application replies heavily on information provided by the express server, the appropriate end-point url must be updated to reflect the URL for your project. If no changes have being made to the Express API defined within this project, then only the 'baseURL' value must be updated with appropriate URL for your project.

![mobile_update_api_endpoints](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_update_api_endpoints.png?raw=true)

### Configuring Firebase
To configure the mobile project to utilize Firebase messaging the steps defined in the below help documents should be followed, utilizing the relevant information for your project.
* Firebase setup for Android https://firebase.google.com/docs/flutter/setup?platform=android
* Firebase setup for IOS https://firebase.google.com/docs/flutter/setup?platform=ios
* Firebase Messaging https://firebase.flutter.dev/docs/messaging/usage/
* Send Messages to topics https://firebase.flutter.dev/docs/messaging/server-integration/#send-messages-to-topics

As part of this process the project must must to conform to the contract required by google services. What this entails is that a 'google-services.json'  has been provided within the project for android and GoogleServicea-info.plist for IOS at the location in the file directory shown below.

![mobile_update_firebase_json](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_update_firebase_json.png?raw=true)

Note that due to the sensitive nature of these files have been kept kept out of source control. 

These files should be generated using  the file generation tool provided in the firebase project associated with your instance of this project. These files will then need to be manually distributed to the build of the project.

![mobile_firebase_generate_plist](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_firebase_generate_plist.png?raw=true)

![mobile_firebase_generate_google_services](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_firebase_generate_google_services.png?raw=true)


# Build and Release
## Android
To create a released build like the one shown below, it is recommended that you use VS code and follow the tutorial provided at https://docs.flutter.dev/development/tools/vs-code. As part of this process, if changes to dependencies, assets or other characteristics of the project such as target version, the values in the .yaml file may need to be changed / updated.

![mobile_update_dependencies](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_update_dependencies.png?raw=true)

## IOS
For build and release for IOS, see https://github.com/Team-Stepping-On-Legos/CS530_Project/wiki/Additional-Considerations-for-IOS.
