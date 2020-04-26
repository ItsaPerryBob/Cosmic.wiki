

Step 1: Install fail2ban

If you have a running Nginx server along with password authentication enabled, then you can go ahead with the fail2ban installation process using the following command: sudo apt-get install fail2ban

Step 2: Configure fail2ban

Fail2ban reads its configuration files in such a way that all the .conf files are read first and the .local files override every setting. Because of this, configurational changes are done in .local files, leaving .conf files untouched.

Step 2.1: Navigate to /etc/fail2ban cd /etc/fail2ban

Step 2.2: Now we need to copy fail2ban.conffail2ban.local: cp fail2ban.conf fail2ban.local

All logging details will show up in /var/log/fail2ban.log

Step 3: jail.local Basic Configuration Again navigate to /etc/fail2ban directory and copy the jail.conf file to jail.local: cp jail.conf jail.local

Step 4: IP Whitelisting You can add any IP address to the ignoreip line that you want Fail2ban to ignore. If you work from single IP address, then it might be beneficial to add it to ignore list. This command does not ban localhost by default. sudo vim /etc/fail2ban/jail.local

[DEFAULT]
# "ignoreip" can be an IP address, a CIDR mask or a DNS host. Fail2ban will not
# ban a host which matches an address in this list. Several addresses can be
# defined using space separator.

ignoreip = 127.0.0.1/8 (Your whitelisted ip like; 123.45.67.89)

Ban Time and Retry Amount
You can set the bantime, findtime and maxretry to make your security level even stronger.
# "bantime" is the number of seconds that a host is banned.
bantime  = 600
# A host is banned if it has generated "maxretry" during the last "findtime"
# seconds.
findtime = 600
maxretry = 3

Step 4: Jail Configuration jail.local contains many jail configurations for services like SSH. Enter the following command to adjust configuration: sudo vim /etc/fail2ban/jail.local

[ssh]
port    = ssh
logpath = %(sshd_log)s
backend = %(sshd_backend)s

When this filter is enabled, it will monitor the auth.log and this will block the IP address from accessing the ssh port after six infractions by a single IP address.

Now all you have to do is restart Nginx and fail2ban: systemctl restart nginx systemctl restart fail2ban

To see the current banlist of fail2ban: fail2ban-client status sshd

For layer 4 add the lines below

$ iptables -A INPUT -i eth0 -p tcp --dport 80 -m state --state NEW -m recent --set --name HTTP
$ iptables -A INPUT -i eth0 -p tcp --dport 80 -m state --state NEW -m recent --rcheck --seconds 30 --hitcount 50 --name HTTP -j DROP
$ iptables -A INPUT -i eth0 -p tcp --dport 443 -m state --state NEW -m recent --set --name HTTPS
$ iptables -A INPUT -i eth0 -p tcp --dport 443 -m state --state NEW -m recent --rcheck --seconds 30 --hitcount 50 --name HTTPS -j DROP
