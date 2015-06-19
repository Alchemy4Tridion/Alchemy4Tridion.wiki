Alchemy plugins have the concept of versions and a review process.  Versions in Alchemy allow you to make fixes, updates, new features, or support for new Tridion versions without affecting a previous version that may have been published.  Previous versions are always available to be installed directly if needed.

## MVP Retreat Notice ##
For purposes of the retreat, the review cycle was disabled and all development versions of plugins were enabled to show up and be downloaded through the Web Store.  This feature will be removed most likely in the week of June 22nd and versions in development status will no longer be shown until they have been approved.

Also note that after Private Alpha testing has completed, all plugins in the repository will most likely be wiped (you are free to upload them again).  Depending on the amount of changes that come from Public Beta the community may need to vote on a 2nd wipe.

## Version Status ##

### Development ###
When a plugin version is first created, it is considered to be in the "**Develdopment Status**".  Versions that are in this status are not available for install through the WebStore unless you have access as a developer to that plugin (TODO: Allow ability to add non-developers to install a plugin in this version).  Any updates to the plugin, either through the WebStore or the Visual Studio build tool, will update a version that is in development status.

Once the version is satisfactory to the plugin author, the version may be submitted for review.

### Waiting For Review ###
Plugin Versions in this state is awaiting for an administrator to review.  Updates to the version and creation of new versions is not allowed while a version of your plugin is waiting for review.  If updates need to be made, the author can either cancel the review (thus returning the version back to development status) or wait for the plugin to be fully reviewed and then create a new one.

Once the version has been approved, it will be in a Published status.  If the version is rejected for any reason, it will be back in development status.

### Published ###
A version that is published will be displayed on the web store and open for installation/downloading. The main "install" button on the plugin's page will download/install the latest version that is in Published status.  Previous "published" versions may also be installed from the plugin page's "previous versions" section.

Versions in the published state are not allowed to be modified for any reason.  If any changes are necessary after the version has been approved, a new version must be created and pushed for review.

## Review Process ##
To Be Written...