1. Download and install [XAMPP for MAC X](https://www.apachefriends.org/download.html).
  1. Open the downloaded **xampp-osx-#.#.#-#-installer.dmg**.
  2. Double click the XAMPP logo.
  3. Follow the on-screen instructions to complete the installation.
2. Download and install [mysql](http://dev.mysql.com/downloads/mysql/)
  1. Open the downloaded **mysql-#.#.##-osx-#.#-x86_64.pkg**.
  2. You will be presented with the opening installer dialog.
  3. Follow the on-screen instructions to complete the installation.
3. Download and install the latest version of [Drupal](http://drupal.org/project/Drupal+project)
  1. Extract the download **drupal-#.#.#.tar.gz**.
  2. Copy the extracted drupal-#.#.# folder into the **/Applications/XAMPP/xamppfiles/htdocs** folder.
4. Start the __apache__ and __mysql__ servers inside the XAMPP control panel.
5. Create an empty __mysql__ database for Drupal to use.
  1. Point your browser to http://localhost/phpMyAdmin/ and click on the “Databases” tab.
  2. Under “Create a new database”, fill in the information for your database. Give it a name (say, “Sample").
  3. Select "utf8_general_ci" under the "Collation" drop-down (must be utf8!).
  4. Click "Create".
6. Optionally create a user with the global privilages to access the new database via Drupal.
  1. This may be accomplished using the http://localhost/phpMyAdmin/ page and then selecting the user tab.
  2. A new user can be created from this page.
  3. Alternatively for simplicity the default mysql user: **username:__root__  password:__<blank>__** can be used.
7. Next, open the terminal ( cmd + space - type - "terminal" - enter ).
  1. Type the following: '''defaults write com.apple.finder AppleShowAllFiles TRUE'''
  2. While holding down **alt**, right click on the **Finder** icon in the dock.
  3. Click **Relaunch**.
  4. It is a necessary step to see the hidden files.
8. Open the drupal-#.#.# folder, earlier copied into the htdocs folder.
  1. Open the file called **.htaccess** via a text editor.
  2. Scroll down almost the end of the file where you'll see a line like: **# RewriteBase /drupal**. Remove the number sign "#".
  3. Hit save.
9. Go to drupal-#.#.#>sites>default
  * Create a new folder called **files**.
  * Make a copy the file **default.settings.php** and rename it to **settings.php**.
  * Hold down the cmd button and mark the **files** folder and **settings.php** and then right click one of them and click on the **Get info** option.
  * Open down the **Sharing & Permissions** part and set the **Privilege Read & Write** for both of the them.
10. Rename the drupal-#.#.# folder to the name of project(project_name).
11. Fire up your browser and go to <http://localhost/project_name>
12. The Drupal website setup wizard should now start.
13. Follow the steps to setup the website.
14. Provide the details for the __mysql__ database that has previously been setup. Also provide the user credentials for the __mysql__ database when prompted.
15. The Drupal website is now setup.

***

* Go back to your terminal and type defaults write com.apple.finder AppleShowAllFiles FALSE to set back the hidden files.
* While holding down **alt**, right click on the **Finder** icon in the dock.
* Click **Relaunch**.

***