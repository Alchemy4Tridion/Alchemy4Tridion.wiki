#  A step by step guide to getting your first Alchemy plugin working

## Installing the server application

1. Go to http://www.alchemywebstore.com/ and (register and) log in. 
1. Look in the Help menu for the download link, and download the MSI.
1. Run the MSI and when prompted for your server admin password, just give it up. You can trust these guys.
1. Open the Tridion Explorer interface in your browser. Verify that there is now an Alchemy entry in that big flyout menu on the left  You know.. under the hamburger. Or just try going somewhere like http://localhost/SDL/#app=wcm&entry=alchemy

## Create the hello world alchemy plugin

1. Create a visual studio solution and in the Package Manager console type the following: 

    Install-Package Alchemy4Tridion.Sample.HelloWorld -Pre

1. Build the solution. You will be prompted to load the plugin to the store. In this step-by-step we'll choose to cancel this upload and do this step manually. 