***Install realmd***

- yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

***Add to Domain***

- realm join --user=sam.guinther-adm@sam.local sam.local

***Login***

- ssh sam@sam.local@web01-sam 