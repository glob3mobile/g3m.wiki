## Create a new GWT application in Eclipse:
- File > New > Web Application Project
- In the New Web Application Project window:
 - Give your project a name and a package
 - Select a location for your project
 - Google SDKs section:
  - Uncheck: Use Google App Engine (we don't need this)
 - Sample Code section:
  - Uncheck: Generate project sample code

## G3M Settings
Go to project properties window and edit Java Build Path settings:
- Projects tab > Required projects on the build path:
 - Add: G3MSharedSDK
 - Add: G3MWebGLSDK
![adding sdk projects reference](http://www.glob3mobile.com/wp-content/uploads/2014/09/wiki_adding-sdk-projects.png)

## Basic project structure
### Create a new Module
- File > New > Module
- New GWT Module window:
 - Select a package: com.g3m.hello.world
 - Give your module a name: HelloWorld
![new gwt module](http://www.glob3mobile.com/wp-content/uploads/2014/09/wiki_new-gwt-module.png)

### Create an application Entry Point
- File > New > Entry Point Class
- New Entry Point Class:
 - Give it a name: HelloWorldEntryPoint
![new entry point](http://www.glob3mobile.com/wp-content/uploads/2014/09/wiki_new_entry_point.png)

### Create an index page
Create the main page for your application:
- File > New > HTML Page
- Give it a name: index
![new html page](http://www.glob3mobile.com/wp-content/uploads/2014/09/wiki_new-index.png)

### Create a cascade style sheet
- Create a new folder called 'style' (or whatever) within the war directory.
- Right click on the folder previously created > New > File
- Give it a name: styles.css
![new css file](http://www.glob3mobile.com/wp-content/uploads/2014/09/wiki_new-styles.png)

### Provide a Proxy
Some map servers are not cross-domain friendly thus you may need a proxy to get your g3m HTML application working. 

Tip: Alternatively you may want to develop your own proxy either PHP or JAVA version.

Tip: If you are sure the server you will be using is cross-domain friendly, you can skip this step.

## Starting with the app
### The Layout
- Define the basic layout on your index page by adding this HTML markup (Add/modify the lines preceded by ** symbol):
```
<!-- HelloWorld/war/index.html -->
<!doctype html>
<html>
  <head>
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">
    **<title>Hello World</title>
    **<link type="text/css" rel="stylesheet" href="style/styles.css">
    **<script type="text/javascript" language="javascript"
              src="com.g3m.hello.world.HelloWorld/com.g3m.hello.world.HelloWorld.nocache.js"></script>
  </head>
  <body>
    <iframe src="javascript:''" id="__gwt_historyFrame" tabIndex='-1'
            style="position: absolute; width: 0; height: 0; border: 0"></iframe>

    **<div id="g3mWidgetHolder"></div>
  </body>
</html>
```
- Define some basic style rules for the layout by adding these CSS lines:
```
/* HelloWorld/war/style/styles.css */
html,body {
  margin: 0px;
  padding: 0px;
  width: 100%;
  height: 100%;
}
#g3mWidgetHolder {
  width: 100%;
  height: 100%;
  overflow: hidden;
}
canvas:focus {
  border: none !important;
  outline: none !important;
}
```
Tip: Feel free to style your layout as you like. This is just an example of a full screen application

### Inherit modules
 - Open the module descriptor previously created (HelloWorld.gwt.xml) and add these lines to enable the use of the required modules:
```
<inherits name="com.google.gwt.http.HTTP" />
<inherits name="org.glob3.mobile.G3MWebGLSDK" />
```
### The g3m Code
 - Open your entry point class and make it look like this code:
```
package com.g3m.hello.world.client;

import org.glob3.mobile.specific.G3MBuilder_WebGL;
import org.glob3.mobile.specific.G3MWidget_WebGL;

import com.google.gwt.core.client.EntryPoint;
import com.google.gwt.user.client.ui.Panel;
import com.google.gwt.user.client.ui.RootPanel;

public class HelloWorldEntryPoint
         implements
            EntryPoint {
   
   private static final String _g3mWidgetHolderId = "g3mWidgetHolder";
   private G3MWidget_WebGL     _widget            = null;

   @Override
   public void onModuleLoad() {
      // TODO Auto-generated method stub
      final G3MBuilder_WebGL builder = new G3MBuilder_WebGL();
      _widget = builder.createWidget();

      final Panel g3mWidgetHolder = RootPanel.get(_g3mWidgetHolderId);
      g3mWidgetHolder.add(_widget);
   }
}
```
## Compile and run