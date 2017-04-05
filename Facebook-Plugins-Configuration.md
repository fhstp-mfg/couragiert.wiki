# Basic

This page will give further information about the used Facebook plugins and scoial plugins and how to connect the Website of couragiert.eu to them. In order to function appropriate it's necessary to perform the following steps:
* Create a real valid user account on facebook.
* Go to https://developers.facebook.com
* Validate as developer and create a new app.
* Add the Website url and domain to the following configuration (**NOTE!!** Change to your website name and domain)
 ![Facebook Developer](http://img5.fotos-hochladen.net/uploads/unbenannter9b62a47f.png)
* Under "App Review" click on the button to make your app public.


## Plugin: Nextend Facebook Connect

The website uses the following Plugin: [Nextend Facebook Connect](https://srd.wordpress.org/plugins/nextend-facebook-connect/), which is updated along the official Facebook API updates. Therefore the changes to the plugin and customization is written down here in order to reproduce it.
1. Deactivate the old plugin under "Plugins" and remove it.
2. Download the latest version from the provided URL above.
3. Go to the settings page of the plugin and enter the APP-ID and APP-Secret of your Facebook application you created previously.
4. Change the Button labels accoring to the image:
![Facebook Buttons](http://img5.fotos-hochladen.net/uploads/nextendfbchanpsueg3idmo.png)
5. Go to the Plugin editing page and choose the Nextend Facebook Connect plugin and edit the following file "nextend-facebook-connect.php", which should be the top file of the file browser anyway on the right.
6. There find the following line: `if ($ID == false) { //Real register` and start a uncommening block with `/*`.
7. Then find go down to the following line `} if ($ID) { //Login` and add *BEFORE* the closing curly bracket the end of the comment block `*/`
8. Change all english Strings according to the following german equivalents:
* Dein Facebookprofil wurde erfolgreich mit dem Account verbunden. Nun kannst du dich leicht mit Facebook anmelden.
* Dieses Facebookprofil ist bereits mit einem anderen Account verbunden. Verbindungsprozess fehlgeschlagen!
* Dein Facebookprofil wurde erfolgreich getrennt von deinem Account.