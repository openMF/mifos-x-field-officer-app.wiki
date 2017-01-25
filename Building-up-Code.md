Assuming you have correctly setup 
* Git
* Gradle
* Android Studio

Follow the steps below to get project up and running on the emulator or device.

**1. Download Zip**
![Download Zip from Github](http://s30.postimg.org/fj3vsdzsx/Screen_Shot_2014_06_23_at_10_42_52_am.png)

**2. Extract it to your preferred location**
![Extract Zip file to Preferred Location](http://s13.postimg.org/u26kqk5uv/Screen_Shot_2014_06_23_at_10_55_54_am.png)

**3. Open Android Studio**

**4. Click on Import Project Option**
![Importing New Project](http://s27.postimg.org/en46lk06b/Screen_Shot_2014_06_23_at_11_00_07_am.png)

*If you don't get this screen you can also Import the Project from File --> Import

**5. Browse to the directory where you cloned(extracted zip) android-client repo and Click OK**
![Choose Project From Extracted Location](http://s24.postimg.org/nry0zarhh/Screen_Shot_2014_06_23_at_11_00_33_am.png)

**6. Let Android studio Import the project and Perform Gradle Initialisation, if any Error due to VCS Pops Up, click on Ignore Option**
![Gradle Initialisation](http://s13.postimg.org/5b791vusn/Screen_Shot_2014_06_23_at_11_03_02_am.png)

**7. After gradle tasks finish you will something like this** (You might need to Sync Gradle Files and Build the project manually. For that Click Build -> Rebuild the Project
![Gradle Task Finish](http://s30.postimg.org/3ky6k4nlt/Screen_Shot_2014_06_23_at_11_03_39_am.png)

**8. Now Connect your Android Phone and Run the Project by clicking on this play button or (Ctrl + R - on Windows & ^R on Mac)**

![Run Android App](http://s13.postimg.org/x8w2d2jzb/Screen_Shot_2014_06_23_at_11_04_24_am.png)

**9. Now Choose your device to run the project on. (Click on Use same device for future launches)**

![Choose Launch Device](http://s23.postimg.org/z287afhvf/Screen_Shot_2014_06_23_at_11_29_18_am.png)

**10. Wait for a few seconds and app should start on your device**

### Enable Support for Annotations
We are using ButterKnife Library for View Injection, this requires Support for Annotations enabled on Android Studio, Here is how you do it.
* Open Android Studio's preference and navigate to _Compiler_ → _Annotation Processors_. Check "Enable annotation processing".
![Android Studio Annotation Processing](http://jakewharton.github.io/butterknife/static/ide-idea1.png)

Once this is done you can compile and run the code on your emulator or device.

I prefer [Genymotion](http://www.genymotion.com/) - Android Emulator it is faster than the emulator Shipped with ADT Bundle.

# Common Errors and their Fixes

## Project SDK Not Defined
1. Close current Project (File->Close project)

You'll get a Welcome to Android Studio Dialog. In that:

2. Click on Configure -> Project Defaults -> Project Structure

3. Click on SDKs in the left column

4. In the middle column Click on Android SDK (with Android icon) OR click + on the top if you don't see an entry with Android icon.

5. Change SDK Home Path and select valid Target

[Android Studio - How to Change Android SDK Path - Stack Overflow ](http://stackoverflow.com/questions/16581752/android-studio-how-to-change-android-sdk-path)

## Could not find com.google.android.gms:play-services:X.X.X
This means we have to install or update "Google Repository"
1. Go to SDK Manager

2. Find "Google Repository" and Install it

3. Restart Android Studio!!
***

To Export an APK use default_key_store.jks
with Password : mifos1234