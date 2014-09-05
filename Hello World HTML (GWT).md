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
- Create a new package within com.g3m.hello.world one and name it `server.proxy`.
- Create a new class inside the proxy package called Proxy
- Implement your own proxy or just copy the one located [here](https://github.com/glob3mobile/g3m/blob/purgatory/WebGL/G3MWebGLDemo/src/org/glob3/mobile/server/proxy/Proxy.java) in this class
- Remember defining the servlet in the web application descriptor file. Open the `war/WEB-INF/web.xml`file and add the lines preceded by ++:
```
<?xml version="1.0" encoding="utf-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns="http://java.sun.com/xml/ns/javaee"
xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" version="2.5">

++	<servlet>
++	    <servlet-name>Proxy</servlet-name>
++	    <servlet-class>com.g3m.hello.world.server.proxy.Proxy</servlet-class>
++	</servlet>
	
++	<servlet-mapping>
++	    <servlet-name>Proxy</servlet-name>
++	    <url-pattern>/proxy</url-pattern>
++	</servlet-mapping>
   
	<!-- TODO: Optionally add a <welcome-file-list> tag to display a welcome file. -->
</web-app>
```

## Starting With The App
### The Layout
- Define the basic layout on your index page by adding this HTML markup (Add/modify the lines preceded by ++):
```
<!-- HelloWorld/war/index.html -->
<!doctype html>
<html>
  <head>
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">
++  <title>Hello World</title>
++  <link type="text/css" rel="stylesheet" href="style/styles.css">
++  <script type="text/javascript" language="javascript"
++          src="com.g3m.hello.world.HelloWorld/com.g3m.hello.world.HelloWorld.nocache.js"></script>
  </head>
  <body>
    <iframe src="javascript:''" id="__gwt_historyFrame" tabIndex='-1'
            style="position: absolute; width: 0; height: 0; border: 0"></iframe>

++  <div id="g3mWidgetHolder"></div>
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

### Inherit Modules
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
## Compile & Run
### Compile
- Google button > GWT Compile... and click on Compile. This way you will get a compilation for deployed mode

![gwt compile](http://www.glob3mobile.com/wp-content/uploads/2014/09/wiki_gwt-compile.png)

### Run
- Right click on HelloWorld project > Run as > Web Application
![run as web application](http://www.glob3mobile.com/wp-content/uploads/2014/09/wiki_run-as-web-appliction.png)
- Open the web browser and go to the URL shown on the Development Mode console in Eclipse:
 - Development mode (previously Hosted mode): `http://127.0.0.1:8888/index.html?gwt.codesvr=127.0.0.1:9997` (Default) 
 - Production mode (previously Web mode): `http://127.0.0.1:8888/index.html` (Default)

Tip: In Development mode you can debug the application. Learn more about compile and debug GWT [here](http://www.gwtproject.org/doc/latest/DevGuideCompilingAndDebugging.html)
 - Going to `http://127.0.0.1:8888/index.html` URL your browser will show you something like this:
![hello world html screenshot](http://www.glob3mobile.com/wp-content/uploads/2014/09/wiki_hello-world-html-1024x820.png)

## Project Code
You can find the full Hello World project [here](https://github.com/glob3mobile/g3m/tree/purgatory/WebGL/HelloWorld)