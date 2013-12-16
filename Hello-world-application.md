## Create and android application
- File -> new -> Android App Project
- Using the wizard you'll have a project with the following aspect:  

![android project](https://dl.dropboxusercontent.com/u/20446978/wikig3m/androidProject.png)

- Now you must add the G3M libraries to your project:
- Right button over your project-> build path -> configure build path  

![android project](https://dl.dropboxusercontent.com/u/20446978/wikig3m/path.png)  

- Click on Android and add the G3MAndroidSDK

![android project](https://dl.dropboxusercontent.com/u/20446978/wikig3m/library.png)  

##Starting with the app

### The Manifest file
Documentation about this file could be find here: [Android Manifest File](http://developer.android.com/guide/topics/manifest/manifest-intro.html)

For correct work of the g3m apps you must to put on manifest the following labels:

    <uses-feature android:glEsVersion="0x00020000" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.INTERNET/>  

And on the app label:  
 android:largeHeap="true"

### The Layout File
You can put the map wherever on the Android app 

### The Java Code
