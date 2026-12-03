# RHCE v10
## Install and cofigure ansible on control node
- Install packages
```
dnf install ansible* -y
```
lub 

```
sudo yum install ansible-core ansible-navigator -yum
```

- Konfiguracja inventory oraz ansible.cfg

`vim inventory`
```
[dev]
node1

[test]
node2

[prod]
node3
node4

[balancers]
node5

[webservers:children]
prod
```
`vim ansible.cfg`
```
[defaults]
remote_user = admin
inventory = /home/student/ansible/inventory
roles_path = /home/student/ansible/roles:/usr/share/ansible/roles
collection_path = /home/student/ansible/mycollection:/home/student/.ansible/collections:/usr/share/ansible/collections

[privilege_escalation]
become = true
become_method = sudo
become_user = root
student@workstation:~/ansible$
```

- test

`ansible all -m ping`


