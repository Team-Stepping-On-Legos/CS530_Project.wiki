# Preface

The below instructions are based primarily on modifications of the following help doc to accommodate the build and test of this project at the date that this wiki was written. 

https://firebase.flutter.dev/docs/messaging/apple-integration/

Please be sure to check the latest information regarding the version of XCode and messaging service you are using.

As a prerequisite to this process, the below items are required:
* Homebrew - https://brew.sh/ 
* Pods - https://formulae.brew.sh/formula/cocoapods

# Configuring XCode and IOS development profile to allow for build and test on IOS

## Changes to XCode 

1. Add the iOS GoogleServices.plist to the runner within Xcode. Make sure the ‘Copy Items If Needed feature is allowed’

    ![apple_0](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_0.png?raw=true)

2. Under the runner tab in xcode in signing and capabilities, sign into the apple developer account that you’re using.

    ![apple_1](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_1.png?raw=true)    

3. After signing in, use the +capabilities button to add push notifications and background modes to the list of capabilities being used.

    ![apple_2](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_2.png?raw=true)

4. Under the capabilities in background modes check off background fetch and remote notifications.

    ![apple_3](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_3.png?raw=true)

5. Within the Podfile the deployment target for each individual service should be set to 12.1

    ![apple_4](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_4.png?raw=true)

## Changes that need to be made within the apple developer profile

### Registering a Key

1. An APN key must be registered and uploaded to firebase in order to give FCM access over the Apple Push Notification Service (or APNs). Within the apple developer profile enter the link in the sidebar called ‘Certificates, Identifiers and Profiles’, Click on the Certificates tab and add a ‘Apple Push Notifications service’ to the certificate.

    ![apple_5](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_5.png?raw=true)

2. Once the key is created, you must download the file and copy the key ID.

    ![apple_6](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_6.png?raw=true)

3. The file should be uploaded into the firebase console. Navigate to your firebase console, then your project. Next to the project overview click the cog and go to ‘project settings’. From the tabs at the top, navigate to cloud messaging. Under the ‘Apple app configuration’ section there will be a spot to include a file with a key ID, the team ID should be found by navigating to https://developer.apple.com/account/#/membership and scrolling down until you find your team ID. Include that here as well.

    ![apple_7](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_7.png?raw=true)
	
### Registering an App Identifier

1. Navigate to the identifiers tab within the apple developer sidebar

2. Press the + button next to the word Identifiers

3. Create a new app Id, click next, then select App and click continue.

    ![apple_8](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_8.png?raw=true)

4. Enter a description and include the bundle id from your app.

5. The bundle id can be found in the runner within the ‘General’ tab

6. Include a device registered to the developer account if you plan on installing directly to that device.

7. Scroll down within the developer account and enable the push notifications capability.

    ![apple_9](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_9.png?raw=true)

### Generating a provisioning profile

1. Under the profiles tab, navigate to register a new profile.

2. Check off ‘iOS App Development’ and click continue

    ![apple_10](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_10.png?raw=true)

3. From the drop down select the app ID you just created

    ![apple_11](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/apple_11.png?raw=true)

4. Make sure that the team and bundle identifier match between the apple developer profile and xcode

