The project tests are developed with [Android Instrumentation](http://developer.android.com/tools/testing/activity_testing.html) test framework and [Android Test Kit](https://code.google.com/p/android-test-kit/) that provides Espresso and other libraries.

## How to Run the Tests

### Command Line

In order to run the tests from the command line, connect a test device and run these commands:

`$ cd android-client`

`$ ./gradlew connectedCheck`

Once the tests are done, the report will be stored in 
mifosng-android/build/outputs/reports/androidTests/connected/index.html

### Android Studio

In order to run the tests in Android Studio, add a test target to the run configuration
*  Build > Edit Configurations > + > Android Tests >
*     Specify Name: Tests
*     Specify Module: mifosng-android
*     Select Target device:
   *       Show chooser dialog if you like to run the tests on a device or 
   *       Emulator if you like to run the tests in an emulator.

