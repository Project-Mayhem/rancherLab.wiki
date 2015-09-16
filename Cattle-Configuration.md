# How To Configure Cattle
All of the following actions and commands assume the user is root. Sudo as necessary...

## CentOS 7
1. Add EPEL repos to /etc/yum.repos.d
2. `yum update`
3. `yum install docker`
4. `firewall-cmd --add-interface=docker0 --zone=trusted`
5. `firewall-cmd --reload`
6. `systemctl start docker.service`
7. `sudo docker run -d --privileged -v /var/run/docker.sock:/var/run/docker.sock rancher/agent:v0.8.1 http://{RANCHER_MASTER_IP}/v1/scripts/{RANCHER_ENVIRONMENT_KEY}`