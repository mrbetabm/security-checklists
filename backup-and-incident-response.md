# Backup and Incident Response Checklist

The basics for small businesses and website owners: be able to restore, and know what to do when something goes wrong.

## Know what you must protect

☐ List websites, databases, servers, email, cloud accounts and business files, with an owner for each.

☐ Decide how much data you can afford to lose and how long you can be offline.

## Backups

☐ Keep at least three copies of important data, on two kinds of storage, with one copy off-site.

☐ Keep one copy offline or immutable, so ransomware or a stolen admin account cannot erase it.

☐ Back up databases, uploaded files, configuration and encryption keys, not only the code.

☐ Automate backups and alert someone when a run fails or the size changes sharply.

☐ Encrypt backups and restrict who can read or delete them.

☐ Test a full restore on a separate machine on a regular schedule and record how long it takes.

## Prepare before an incident

☐ Write down who decides, who fixes and who informs customers, with phone numbers kept offline.

☐ Know how to contact your host, domain registrar, bank and legal adviser.

☐ Turn on logging and keep logs long enough to investigate, away from the server that creates them.

☐ Use multi-factor authentication on email, hosting, domain and admin accounts.

## When something happens

☐ Note the time and what you saw. Keep a simple timeline of every action.

☐ Isolate affected machines from the network. Do not wipe or reinstall before evidence is saved.

☐ Copy logs, suspicious files and a disk or server snapshot.

☐ From a clean device, change passwords, revoke sessions and rotate API keys.

☐ Find how the attacker got in and close that path before restoring.

☐ Restore from a backup made before the compromise and check it for backdoors.

☐ Check which data was exposed and meet any legal duty to notify people or authorities.

## Afterwards

☐ Watch logs and accounts closely for several weeks.

☐ Write what happened, what worked and what to change, then assign each action to a person.

## Need help?

Incident cleanup and security review: https://bugpentest.com | https://www.fiverr.com/adhikary2019 | https://www.upwork.com/freelancers/~01fa1215fafe8fd56b
