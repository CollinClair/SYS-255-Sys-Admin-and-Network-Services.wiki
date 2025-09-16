- DHCP (Dynamic Host Configuration Protocol)

- Dora The IP explorer (Discover Offer Request Acknowledge)

- Unicast (1-1) Multicast (1-Many) Broadcast (1-Everybody)

- If multiple DHCP servers try and respond, the 2 DHCP servers will fight to send you 2 responses (Will create a DDOS)

- Scope- Range of IPS a DHCP server can lease out

-Lease Temp assignment of IP for DHCP client, managed by DHCP server

-T1=50% of lease ; T2=87.5% of lease

- BOOTP: Older protocol which DHCP replaces w/extra feature like Leases and Network settings/options

- Wireshark DHCP packets= udp.port==67

- ipconfig/renew

- Before you make any changes to the config file. MAKE A BACKUP

- Disable Remote SSH access as Root (Also in config files)

- Linux File Permissions
. Read Write Execute
.chmod (change mod command)
.o- other g-group usr- user/you
.Journal CTL
.