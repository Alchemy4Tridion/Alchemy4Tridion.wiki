If like me you are getting 500 errors from the Alchemy admin page when you are trying to install and want to find out what's happening; here is a quick guide to getting more useful error messages.

1. Locate the web.config file for Alchemy    
Normally found at 'C:\Program Files (x86)\Tridion\web\Alchemy' but that depends on where you installed Tridion...

2. Update the 'system.web' configuration element    
Add a \<customErrors mode="Off" /\> child element.

3. Recycle the alchemy application pool

4. Retry    
Now the browser will receive a full error message from ASP.Net.