In this lab I will be configuring a new VM! docker01 will be used to run docker containers. It runs Ubuntu server, and that entailed a new set of steps for initial configuration.
- Using adduser to add a new user
- Changing the password using passwd
- Adding it to the sudo group using usrmod -G
- Changing the host name by modifying cloud.cfg, the hostname file, and the hosts file.
- And changing the IP settings by modifying the netplan config files.
