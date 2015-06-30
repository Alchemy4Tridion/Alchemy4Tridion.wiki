#  A step by step guide to getting your first Alchemy plugin working

## Installing the server application

1. Go to http://www.alchemywebstore.com/ and (register and) log in. 
1. Look in the Help menu for the download link, and download the MSI. (Installer download requires you to be logged in.)
1. Run the MSI on your Tridion server(s).  Note that when prompted for a Window's admin credentials, this is completely OPTIONAL.  The core functionality of Alchemy does not require this.  You'll get an error message saying that impersonation is required if using any advanced feature or plugin that requires administrator privileges (as of 0.4.2 release only the Servicer Plugin uses impersonation).
1. Open the Content Management Explorer in your browser. Verify that there is now an Alchemy entry in that big flyout menu on the left  You know.. under the hamburger. Or just try going somewhere like http://localhost/SDL/#app=wcm&entry=alchemy.  If you are pre-SP1, it will be an item in the Option Panels.

## Create the hello world alchemy plugin

The following steps uses the HelloWorld Nuget package, which will all the files necessary in your project for a working Hello World type of plugin.  This project can be used as a reference point or for you to extend.  If extending, ensure that you change the Service name (in your API Controller), command names, and give your plugin a valid unique name of its very own.  You can also view the source of the HelloWorld plugin at https://github.com/Alchemy4Tridion/Alchemy4Tridion.Plugins.Sample.HelloWorld.

1. Create a new Class Library project in Visual Studio.  Note that the HelloWorld nuget package will install content files using your project's namespace.

2. In the Package Manager console type the following: 

    Install-Package Alchemy4Tridion.Sample.HelloWorld -Pre

3. Alternatively to #2, you can also right click your class library project use the "Manage Nuget Packages" option to search and install the HelloWorld package.

4. Build the solution. You will be prompted to upload the plugin to the store. At this stage, we'll choose to cancel this upload and do this step manually. 

5. Go to the Alchemy page in your Content Management Explorer (see above) and click on the Plugins tab. This takes you to a screen which has a drop target that can accept your plugin. The text says "Drop a plugin - Upload a Alchemy Plugin DLL to install it now". Actually the file you are looking for has a .a4t extension. Assuming you made a debug build, you should find it in the /bin/Debug folder of your solution. Locate this file and drag/drop it onto the target. You'll get a Message Center dialog letting you know whether the plugin was installed successfully or not.

6. Plugins do require a page reload in order for them to show up in the Tridion GUI. After installing (or uninstalling) a plugin, a reload icon will appear at the top bar of the Alchemy UI.  You can either click that or use your browser's Reload Page button.

7. Go to the Content Explorer view and notice the new Hello World button in the ribbon bar and the Hello World item in the context menu.

8. Pat yourself on the back.  You just created an Alchemy4Tridion plugin!

## Create an Alchemy4Tridion Plugin From Scratch

1. Create a new Class Library project in Visual Studio.

2. In the Package Manager console type the following: 

    Install-Package Alchemy4Tridion.Plugin -Pre

3. Alternatively to #2, you can also right click your class library project use the "Manage Nuget Packages" option to search and install the Alchemy4Tridion.Plugin package.

4. Rename the installed ServiceController to your liking.  In the 2nd argument of the AlchemyRoutePrefixAttribute on the controller, feel free to rename "Service" as well.  Note that this is the name that you'll use in your JavaScript to call your service.  If you do not require a web service for your plugin, go ahead and delete ServiceController.

5. Add any static files that your plugin needs (JavaScript, CSS, images, .ascx controls, .aspx views, etc) under a /Static/ or /Assets/ folder in your project.  Note that you can organize your static files anyway you want within the static folder, but at build time the plugin package will put them in specific folders (ie all of your JavaScript files will end up in /assets/js/ of the plugin package).

6. Add any Config classes that represent configuration elements of the traditional Editor.config file.

7. Build your project.

8. If you want to upload your project to the web store, complete the dialog that pops up after supplying your credentials.

9. If you want to test your plugin directly w/o uploading to the web store, find your .a4t file in the /bin/Debug/ folder of your project (assuming you build under the Debug target).  You can drag and drop this in the "Plugins" tab of the Alchemy UI.