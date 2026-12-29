# Visual FoxPro Maintenance Checklist

For businesses that still depend on a Visual FoxPro application. Microsoft ended extended support for Visual FoxPro 9 in January 2015, so keeping it healthy is your own responsibility.

## Secure what you have

☐ Collect the source code, project files, forms, reports and class libraries, and keep them in version control.

☐ Keep a copy of the development tools, runtime files, installers and any third-party controls, with their licences.

☐ Write down how to build the program and how to install it on a new computer.

## Protect the data

☐ Back up DBF, CDX, FPT and database container files (DBC, DCT, DCX) together, while the application is closed.

☐ Test restoring a backup and opening the data on a separate machine.

☐ Watch table and memo file sizes. Each has a 2 GB limit, so plan archiving early.

☐ Reindex and pack tables during maintenance windows, with exclusive access and a fresh backup.

## Keep the network stable

☐ Use reliable wired connections and power protection for machines that write to shared data.

☐ If indexes or tables get corrupted often, check network hardware, power settings and file server caching settings.

☐ Exclude data files from antivirus real-time scanning only if it causes locking, and scan them on a schedule instead.

## Control access

☐ DBF files can be copied and opened outside the program. Limit folder permissions to the people who need them.

☐ Do not expose the data share or the server to the internet.

☐ Keep passwords out of source code and tables in plain text.

## Plan the future

☐ Test the application on new Windows versions before upgrading office computers.

☐ Remember that it is a 32-bit program and needs matching 32-bit drivers.

☐ Document business rules now, so a later move to another platform or database is possible.

## Need help?

Visual FoxPro bug fixing and maintenance: https://bugpentest.com | https://www.fiverr.com/adhikary2019 | https://www.upwork.com/freelancers/~01fa1215fafe8fd56b


Lost the source code? Visual FoxPro source code recovery: https://bugpentest.com/foxpro-reconstruction/
