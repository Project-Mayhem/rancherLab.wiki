# How To Configure Cattle
1. Add EPEL repos to /etc/yum.repos.d
2. `yum update`
3. `yum install docker`
4. `firewall-cmd --add-interface=docker0 --zone=trusted`
5. `firewall-cmd --reload`
6. `systemctl start docker.service`