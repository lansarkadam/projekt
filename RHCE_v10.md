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

- test ping

`ansible all -m ping`

## Configure repo in all nodes

`vim repo.yml`

```
---
- name: Repo configuration
  hosts: all
  tasks:
    - name: Import a key from url
      rpm_key:
        key: http://repo.example.test/rhel10/RPM-GPG-KEY-redhat-release
    - name: Add BaseOS
      ansible.builtin.yum_repository:
        name: baseos-internal
        description: BaseOS YUM repos
        file: baseos-internal
        baseurl: http://repo.example.test/rhel10/BaseOS/
        gpgcheck: yes
        gpgkey: http://repo.example.test/rhel10/RPM-GPG-KEY-redhat-release
        enabled: yes
    - name: Add AppStrem
      ansible.builtin.yum_repository:
        name: appstream-internal
        description: AppStream YUM repos
        file: appstream-internal
        baseurl: http://repo.example.test/rhel10/AppStream/
        gpgkey: http://repo.example.test/rhel10/RPM-GPG-KEY-redhat-release
        gpgcheck: yes
        enabled: yes
```

`ansible-playbook repo.yml`

