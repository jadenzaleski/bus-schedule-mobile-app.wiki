Below are instructions to download and run the project on your local machine. For instructions on how to install the application on your Android device, click [here](/Home/Getting-Started/Android-Download).

**Before you begin,** you must have the latest version of [Android Studio](https://developer.android.com/studio) installed.

## Clone Current Repository

1. Open a new terminal at the folder of your desired destination.
2. run `git clone https://gitlab.csi.miamioh.edu/2024-capstone/bus-schedule-mobile-app/bus-schedule-mobile-app.git`
3. Verify download.

## Open Project

1. Open Android Studio and click Open, navigate to bus-schedule-moblie-app \> **BusApp**.
2. Select the BusApp folder and click **Open**.
3. Select **Trust Project** if prompted.
4. Wait for Gradle to download and install all necessary dependencies.
5. When complete, select File \> **Sync Project with Gradle Files** to verify Gradle has properly imported all dependencies.

## Google API Key

For reference/help go to [Use Google API Key](https://developers.google.com/maps/documentation/javascript/get-api-key)

1. Go to Google's Developer Console
2. Click the Navigation Menu Button on the left side of the screen to view the navigation menu
3. Hover over APIs & Services, Click on Credentials
4. Click on + Create Credentials
5. Click on Create API Key
6. Follow the dialogs to create your API Key, this will include adding \*_payment information_ (Do a free trial account to not be charged past $200).
7. Copy the API Key to the meta-data of the `AndroidManifest.xml` file

\*_Payment_ works as follows: Google grants a user $200 a month for **free** to submit API Requests. Google API payments typically operate on a pay-as-you-go model, where users are charged based on their usage of Google Cloud services. On a **FREE TRIAL ACCOUNT**, once the $200 monthly free credit is exhausted, the API Key's usage will be **stopped** for the month. To check billing information for your account, go to Google Developer Console \> Navigation Menu \> Billing.

## Running Project

Android Studio can deploy your application to an emulator, or a physical Android device,

#### Emulator

1. Select Tools \> Device Manager \> +, Then select your desired device and click **Next**.
2. Select your desired system image and click **Next**.
3. Name your AVD and click **Finish**
4. Select a device to the left of the play button in the toolbar if a device does not automatically populate.
5. Select Run \> **Run 'app'**.
6. You should see the device running in Tool Windows \> **Device Manager**

#### Android Device

1. Enable **Developer Settings** for your specific device (this varies per device so look up online).
2. Enable **USB Debugging** in Android Developer Settings.
3. Get a cord to plug your Android device into your computer.
4. **Allow** USB Debugging from the computer on your phone.
5. Select Run \> **Run 'app'** (Your specific device's name/type should be visibly seen from within the IDE).
6. After some time the app should automatically start up on your mobile Android device