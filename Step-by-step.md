#  A step by step guide to getting your first Alchemy plugin working

## Installing the server application

1. Go to http://www.alchemywebstore.com/ and (register and) log in. 
1. Look in the Help menu for the download link, and download the MSI.
1. Run the MSI and when prompted for your server admin password, just give it up. You can trust these guys.
1. Open the Content Management Explorer in your browser. Verify that there is now an Alchemy entry in that big flyout menu on the left  You know.. under the hamburger. Or just try going somewhere like http://localhost/SDL/#app=wcm&entry=alchemy

## Create the hello world alchemy plugin

1. Create a visual studio solution and in the Package Manager console type the following: 

    Install-Package Alchemy4Tridion.Sample.HelloWorld -Pre

1. Build the solution. You will be prompted to upload the plugin to the store. At this stage, we'll choose to cancel this upload and do this step manually. 
2. Go to the Alchemy page in your Content Management Explorer (see above) and click on the Plugins button. This takes you to a screen which has a drop target that can accept your plugin. The text says "Drop a plugin - Upload a Alchemy Plugin DLL to install it now". Actually the file you are looking for has a .a4t extension. Assuming you made a debug build, you should find it in the /bin/Debug folder of your solution. Locate this file and drag/drop it onto the target. 