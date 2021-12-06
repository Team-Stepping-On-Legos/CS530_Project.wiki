# Configuration
## Preface
Since the project involves the use of push notifications, several additional considerations must be made to enable this feature for IOS. Additional information on how this can be done can be found at https://github.com/Team-Stepping-On-Legos/CS530_Project/wiki/Additional-Considerations-for-IOS.

Additional information/documentation for the mobile application API can be found at https://team-stepping-on-legos.github.io/CS530_Project_Mobile/

## Configuring the Mobile Application
### Configuring Endpoints
Due to the fact that the Mobile Application replies heavily on information provided by the express server, the appropriate end-point url must be updated to reflect the URL for your project. If no changes have being made to the Express API defined within this project, then only the 'baseURL' value must be updated with appropriate URL for your project.

![mobile_update_api_endpoints](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_update_api_endpoints.png?raw=true)

### Configuring Firebase Messaging
To configure the mobile project to utilize Firebase messaging the steps defined in the below help documents should be followed, utilizing the relevant information for your project.
* Firebase setup for Android https://firebase.google.com/docs/flutter/setup?platform=android
* Firebase setup for IOS https://firebase.google.com/docs/flutter/setup?platform=ios
* Firebase Messaging https://firebase.flutter.dev/docs/messaging/usage/
* Send Messages to topics https://firebase.flutter.dev/docs/messaging/server-integration/#send-messages-to-topics

Additionally for the messaging feature to function as intended, the project must to conform to the contract required by google services. What this entails is that a 'google-services.json' has been provided in the location shown below and that the file is in the expected format. 

![mobile_update_firebase_json](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_update_firebase_json.png?raw=true)

Due to the sensitive nature of this file it has been kept kept out of source control. If the file is updated, this file will need to be manually distributed to the new instance of the project.

In the case a new 'google-services.json' is required, the contents of the 'env.js' file should conform to the format shown below, where all 'XXXXXXXXXXXXXX' values have been replaced by the appropriate values for your project.

```
{
  "project_info": {
    "project_number": "XXXXXXXXXXXXXX",
    "project_id": "XXXXXXXXXXXXXX",
    "storage_bucket": "XXXXXXXXXXXXXX"
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": "1:XXXXXXXXXXXXXX:android:XXXXXXXXXXXXXX",
        "android_client_info": {
          "package_name": "XXXXXXXXXXXXXX"
        }
      },
      "oauth_client": [
        {
          "client_id": "XXXXXXXXXXXXXX.apps.googleusercontent.com",
          "client_type": 1,
          "android_info": {
            "package_name": "com.example.XXXXXXXXXXXXXX",
            "certificate_hash": "XXXXXXXXXXXXXX"
          }
        },
        {
          "client_id": "XXXXXXXXXXXXXX.apps.googleusercontent.com",
          "client_type": 3
        }
      ],
      "api_key": [
        {
          "current_key": "XXXXXXXXXXXXXX"
        }
      ],
      "services": {
        "appinvite_service": {
          "other_platform_oauth_client": [
            {
              "client_id": "XXXXXXXXXXXXXX.apps.googleusercontent.com",
              "client_type": 3
            }
          ]
        }
      }
    }
  ],
  "configuration_version": "1"
}
```

# Build and Release
## Android

## IOS

