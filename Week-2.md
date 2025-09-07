This week, we focused on DNS and user/computers in Active Directory.

Some common DNS record types are:
* A records, which map domain names to IPv4.
* AAAA records, which map domain names to IPv6
* CNAME records, which map aliases of domains.
* PTR records, which are for reverse lookups and map IP addresses to domain names.
* MX records, which specify mail servers for a domain.


For the lab this week, I created a domain controller/DNS server, added computers to the domain, and configured new domain user accounts. There are now two administrator accounts: One local account, and one domain account. There is also a power user domain account, which should be the one used for domain admin tasks.

When adding new computers to the network, it is essential to assign them the DNS server of 10.0.5.5, the DNS server for the domain.

The deliverables for this week's lab and DNS assignment are below.

[SYS-255 Lab 02.docx](https://github.com/user-attachments/files/22199160/SYS-255.Lab.02.docx)
[Deliverables.docx](https://github.com/user-attachments/files/22199161/Deliverables.docx)
