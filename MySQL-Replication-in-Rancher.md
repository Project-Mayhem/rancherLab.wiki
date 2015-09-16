# Goals
* Implement a single-master-multiple-slave MySQL database replication scheme in Rancher
* Use a single MySQL Docker image for both master and slave container types
* Use an etcd container to hold state information for new MySQL instances

# Proposed etcd State Information
* /mysql/nextid
* /mysql/master/ip
* /mysql/master/replicationfile
* /mysql/master/logposition
* /mysql/master/dbdumpfile

# Helpful Links
http://www.rackspace.com/knowledge_center/article/set-up-mysql-master-slave-replication

https://www.digitalocean.com/community/tutorials/how-to-set-up-master-slave-replication-in-mysql

http://stackoverflow.com/questions/21143535/how-to-assign-local-variable-with-a-remote-command-result-in-bash-script

https://coreos.com/etcd/docs/latest/getting-started-with-etcd.html#reading-and-writing-from-inside-a-container


