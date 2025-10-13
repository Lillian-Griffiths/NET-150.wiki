This week, we focused on file servers and their related group policy.

An important command to allow the file server to work through the firewall is: _netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes_


Important thing to remember: GPOs must be linked to the correct location that has the users it will apply to. I made the mistake of accidentally linking the GPO to the location with the security group rather than the that contains the users within the security group, which tripped me up for a while.

Also, when editing permissions to access the share, you must disable inheritance to allow you to remove the default permissions for who can access it.

