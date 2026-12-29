# WordPress Hardening Checklist

For a healthy site you own or manage. If it is already hacked, start with the [recovery checklist](hacked-wordpress-recovery.md). Take a backup before changing anything.

## 1. Updates

☐ Keep WordPress core, themes and plugins up to date

☐ Delete unused and abandoned plugins and themes, not just deactivate them

☐ Never install nulled or pirated plugins or themes

☐ Run a PHP version that still receives security fixes

## 2. Accounts and login

☐ Turn on two-factor login for every administrator

☐ Use long, unique passwords from a password manager

☐ Give each user the lowest role that does the job, and remove old accounts

☐ Limit repeated login attempts

## 3. Configuration

☐ Add define('DISALLOW_FILE_EDIT', true); to wp-config.php

☐ Keep WP_DEBUG_DISPLAY off on the live site

☐ Block PHP execution inside wp-content/uploads

☐ Disable XML-RPC if nothing needs it

☐ Set folders to 755 and files to 644, and restrict wp-config.php further if your host allows

## 4. Server and network

☐ Force HTTPS everywhere

☐ Use SFTP instead of plain FTP

☐ Put a web application firewall in front of the site

☐ Remove stray backups, .git folders and .env files from the web root

## 5. Backups and monitoring

☐ Keep automatic backups away from the web server

☐ Test that a backup actually restores

☐ Monitor file changes, new administrator accounts and uptime

Need help? https://bugpentest.com | https://www.fiverr.com/adhikary2019 | https://www.upwork.com/freelancers/~01fa1215fafe8fd56b
