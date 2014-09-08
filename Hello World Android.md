The code of this app can be found on: [Hello World App Code Source](https://github.com/glob3mobile/g3m/tree/purgatory/Android/HelloWorld)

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
    <uses-permission android:name="android.permission.INTERNET"/>  

And on the app label:  
 android:largeHeap="true"

[Manifest Code](https://github.com/glob3mobile/g3m/blob/purgatory/Android/HelloWorld/AndroidManifest.xml)

### The Layout File
You can put the map wherever on the Android app, for example you can use a LinearLayout to put the map in:

   <LinearLayout
           android:id="@+id/glob3"
           android:layout_width="fill_parent"
           android:layout_height="fill_parent"
           android:orientation="horizontal" >
    </LinearLayout>


With this code we will have a map in a complete screen, all this stuff is Android common code.  
[Layout Code](https://github.com/glob3mobile/g3m/blob/purgatory/Android/HelloWorld/res/layout/activity_main.xml)


### The Java Code

In the main activity of your android class:

public class MainActivity extends Activity {
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
		
		final G3MBuilder_Android builder = new G3MBuilder_Android(this);
		
		G3MWidget_Android g3mWidget = builder.createWidget();

		 final LinearLayout layout = (LinearLayout) findViewById(R.id.glob3);
	     layout.addView(g3mWidget);
		
	}

You have to declare a Builder. G3M follow the design pattern Builder  
[Builder Pattern](http://en.wikipedia.org/wiki/Builder_pattern)  

After declare the builder , you can build the widget as you want (This is the minimal code) simply setting parameters.  

Finally you create the Widget with -->  builder.createWidget();  

Finally you add the G3MWidget_Android (This object is an Android View) to your defined layout

[The Java Class](https://github.com/glob3mobile/g3m/blob/purgatory/Android/HelloWorld/src/com/glob3mobile/helloworld/MainActivity.java)

Execute your app and you will have: 
 
![Simple Globe](https://dl.dropboxusercontent.com/u/20446978/wikig3m/simpleGlobe.png)



