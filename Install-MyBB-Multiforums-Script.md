# Server Requirements :

* Linux web server (Windows servers not tested but may still work ok)
* PHP 4 or PHP 5 support
* MySQL or MySQLi database support
* Ability to edit server httpd.conf file, or to have your web host do this for you (for subdomains)
* .htaccess support with mod_rewrite installed
* You must have a top level domain (TLD) for this version of the script, it cannot be run from inside of a subdomain
* Paid web hosting is HIGHLY recommended

Installing the MyBB Multiforums Mod on your server:

Installation of the MyBB Multiforums Mod is rather easy, but may become complicated at certain points. This installation guide will walk you through the installation process step by step with clear instructions and pictures, as necessary.

# Step 1:

First you must enable support for wildcard subdomains on your server. This is essential as without this support hosted forums will not work properly. To enable wildcard subdomain support on your server you will need to open your server's httpd.conf file and edit it. (WARNING: Make a backup first! We are not responsible for damage caused to your server by following these instructions!)

Find a line similar to:

ServerAlias www.domain.com domain.com

Change to:

ServerAlias www.domain.com domain.com *.domain.com

Of course you will want to replace domain.com with your real domain name. Save the changes. If you have set things up correctly you should be able to visit http://anysubdomain.yourdomain.com in your web browser and be redirected to your main webpage.

If you do not have access to your httpd.conf file, or you are unsure of what to do here, please contact your web host and tell them that you want to enable "wildcard subdomains" or "catch all subdomains". For more information on enabling wildcard subdomains, see here and follow the directions in Step 2 of the document.

# Step 2:

Next you need to install a copy of MyBB 1.4. Download a copy of MyBB 1.6.7 from here and install it on your server following the instructions in the MyBB download package.

When you install MyBB 1.6.7, you must:

* Install it to a subfolder on your site, like yoursite.com/mybb or yoursite.com/forums
* Install it with the database prefix mybb_
* Install it using the MySQL or MySQLi database type
* Install it on a database where the password only contains letters and numbers
* It is recommended after installing MyBB that you install any themes you want your free forums to have access to, however themes can also be installed after the installation of the Multiforums script.

# Step 3:

Now you need to add our .htaccess code to your .htaccess file. Open up the included htaccess.txt file included with our script. It will look something like:

Options +FollowSymLinks
Options +Indexes
RewriteEngine On
RewriteCond %{ENV:REDIRECT_STATUS} ^$
RewriteCond %{HTTP_HOST} !^www\.yourdomain\.com$ [NC]
RewriteCond %{HTTP_HOST} ^(www\.)?([^\.]+)\.yourdomain\.com$ [NC]
RewriteRule (.*) /mybb/$1 [L]

You will need to change the parts in BOLD to match your site's information. Change the yourdomain parts to the beginning of your domain name. Change the .com part to your domain's extension if it is different, like .co.uk or .info. Change the mybb part to the name of the folder where you installed your copy of MyBB.

Once you have done this, paste this code in a file named .htaccess in the public_html or ROOT directory of your site. You can also rename htaccess.txt to .htaccess (If using Notepad / Wordpad you can save the file as ".htaccess" with the quotes to force it to save the file with the correct extension) and upload with FTP.

IMPORTANT: If you installed an earlier version of the MyBB or AEF Multiforums Script on this domain, you will need to replace the code below in your .htaccess file with the new code above.

Options +FollowSymLinks
RewriteEngine On`

Your old forums will still work once you replace the old .htaccess code with the new .htaccess code.

# Step 4:

Upload the included files inside of the "mybb" folder to your server to where you installed MyBB. Be sure to upload them so that the MyBB directory structure is intact. You will be asked to overwrite some default MyBB files with the multiforums files. Say YES to any such prompts.

# Step 5:

CHMOD the following files and directories to the following values:

public_html > mybb > inc > config.php to 777
public_html > mybb > users to 777
Substitute mybb above with the name of the directory where you are installing this script. You can CHMOD files using CPanel's file manager or your FTP client.

# Step 6:

In your web browser, visit www.yoursite.com/mybb/install/index.php. This will launch the multiforums installer. First read the license agreement presented to you and then click "Continue Installation" at the bottom of the page.

After accepting the license agreement you will be presented with a page that will check your file permissions. Assuming you chmodded all of the files correctly in Step 6, you should be able to click on "Continue Installation" at the bottom of the page. If a file is marked as read-only by the installer, please CHMOD the file to 777.

Next you will be presented with a page that will prompt you for some basic information required to set up the multiforums script. Fill in each required piece of information and then click on Submit at the bottom of the installer when finished.

The forum installer will then insert the database tables and inserts into the database for you.

Lastly, you will be presented with an installation complete screen. You will also be presented with links to the forum installer and to the Host Admin Control Panel.

# Step 7:

Delete the install directory from your server.

Installation Complete!