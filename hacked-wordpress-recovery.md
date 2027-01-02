# Hacked WordPress Recovery Checklist

For site owners and agencies. Work only on sites you own or are authorised to manage.

## 1. Contain

☐ Back up files and database as they are now, and keep that copy offline for investigation

☐ Put the site in maintenance mode if visitors are being redirected or served malware

☐ Save server and access logs before they rotate

## 2. Find the damage

☐ Compare core files with a clean copy (wp core verify-checksums)

☐ Look for PHP files in wp-content/uploads

☐ Review administrator accounts and scheduled tasks for anything unknown

☐ Check .htaccess, wp-config.php and the database for injected code and spam links

## 3. Clean

☐ Replace core, themes and plugins with fresh copies from trusted sources

☐ Remove nulled, abandoned and unused plugins and themes

☐ Delete backdoors and unknown users

## 4. Lock it down

☐ Change all passwords (WordPress, hosting, FTP, database) and reset the security salts

☐ Revoke all Application Passwords on every account, then recreate only the ones still needed (they are separate from the login password)

☐ Turn on two-factor login and limit login attempts

☐ Update everything and disable file editing in the dashboard

## 5. Verify and recover

☐ Rescan, then request a review in Google Search Console if the site was flagged

☐ Set up automatic backups and monitoring

☐ Find out how the attacker got in, or it can happen again

Need help? https://bugpentest.com | https://www.fiverr.com/adhikary2019 | https://www.upwork.com/freelancers/~01fa1215fafe8fd56b
