Assuming you have correctly setup 
* Git
* Gradle
* Android Studio

Follow the steps below to get project up and running on the emulator or device and start developing on top of it:

Clone the Project From Github to Local Machine
* Download Zip -> Extract it to your preferred location.
* Clone using Terminal
* Clone using Desktop

* Open **Android Studio**
* Click on **File** -> **Import**
* Browse to the directory where you cloned openMF/android-client repo
* Choose the android-client folder and click ok

### Enable Support for Annotations
We are using ButterKnife Library for View Injection, this requires Support for Annotations enabled on Android Studio, Here is how you do it.
* Open Android Studio's preference and navigate to _Compiler_ → _Annotation Processors_. Check "Enable annotation processing".
![Android Studio Annotation Processing](http://jakewharton.github.io/butterknife/static/ide-idea1.png)

Once this is done you can compile and run the code on your emulator or device.

I prefer [Genymotion](http://www.genymotion.com/) - Android Emulator it is faster than the emulator Shipped with ADT Bundle.