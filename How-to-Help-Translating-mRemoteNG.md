## Translate mRemoteNG

* Download and install [Zeta Resource Editor](http://www.zeta-resource-editor.com/).
* Download the latest [Resources.resx](http://github.com/rmcardle/mRemoteNG/raw/master/mRemoteV1/My%20Project/Resources.resx) (right-click and choose "Save target as" or "Save Link As") file from GitHub.
* Check the [mRemoteNG repository on GitHub](http://github.com/rmcardle/mRemoteNG/tree/master/mRemoteV1/Language) to see if a translation has already been started for your language. If so, download it to the same folder as Resources.resx.
* Open Zeta Resource Editor.
* Click "Create new project" in the ribbon bar.
* Name it "mRemoteNG".
* Click "OK".
* On the left side, in the Project files pane, right-click on "mRemoteNG".
* Select "Add file group to project".
* Browse for and open "Resources.resx".
* Click "Close resource files" in the ribbon bar.
* If you are starting a new translation:
    * On the left side, in the Project files pane, right-click on the file group that was created under "mRemoteNG".
    * Select "Create new file for language".
    * Select your language in the "New language" drop down.
    * Leave the "New file name" unchanged.
    * Make sure "Copy texts from reference language" is unchecked.
    * Click "OK".
* If you downloaded an existing translation:
    * On the left side, in the Project files pane, right-click on the file group that was created under "mRemoteNG".
    * Select "Add files to file group".
    * Browse for and open the translation file.
* On the left side, in the Project files pane, double-click the file group.
* You will now see the resource grid. Fill in the boxes for your language.
    * You don't have to translate everything. A partial translation is better than nothing.
    * If you don't fill in a box, the English text will be used.
    * Don't fill in a box if the text isn't different from the English text.
    * Some strings have tags such as {0}. These are filled in later. Be sure to include all of the tags from the original text in your translation. The tags do not have to be in order, but they all must be there.
    * Save often by clicking "Save all files" in the ribbon bar.
* Once you have completed the translation, [post the resx file you created to the forum](http://forum.mremoteng.org/viewforum.php?f=9) or [e-mail it to us](mailto:translations@mremoteng.org). Include your full name so that I can give you credit in CREDITS.TXT.

## Translate the Installer

* Download the [English text for the installer](http://github.com/rmcardle/mRemoteNG/raw/master/Installer/Language/english.nsi).
* Rename the file to the name of your language.
* Edit the file.
    * Change ${LANG_ENGLISH} to your language.
    * Translate the text inside the quotation marks.
* Once you have completed the translation, [post the resx file you created to the forum](http://forum.mremoteng.org/viewforum.php?f=9) or [e-mail it to us](mailto:translations@mremoteng.org). Include your full name so that I can give you credit in CREDITS.TXT.
