This week, we focused on Apache web servers and Linux domain joins.

To join a Linux host to an AD domain, you must:

1. Configure the Linux host with proper network settings, a DNS server, and a proper hostname.
2. Install realmd, samba, samba-common, oddjob, oddjob-mkhomedir, and sssd.
3. Use the command `realmd join lillian.local`
4. Type the Authorized User's password.
5. Done!

To configure Apache you must:

1. Install httpd.
2. Allow http traffic through the firewall with the command `sudo firewall-cmd --permanent --add-service=http`, and do the same for https traffic.
3. Start the server with the command `sudo systemctl start httpd`, and make it start on boot with `sudo systemctl enable httpd`
4. Edit the content of the web server in /var/www/html/.