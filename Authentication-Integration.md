# Github OAuth

# API Token

# LDAP
[https://github.com/rancher/rancher/wiki/Ldap-Auth-Configuration](https://github.com/rancher/rancher/wiki/Ldap-Auth-Configuration)
Can manage user access to environments based on group membership

TLS connection to LDAP supported

**memberOfField** in Rancher LDAP config defines what field to look for to decide user rights in an environment.  

This means that if Rancher used to manage a landlord env, then all of the tenants need access-control granted through the landlord.  

Landlord would provide the following protection:
# Rancher API access to the env

