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

## Create directory roles an download roles
`mkdir roles`

`cd roles`

`vim requirements.yml`

```
---
- src: https://github.com/9brandon2/ansible-role-haproxy/archive/4.2.3.tar.gz
  name: haproxy

- src: https://github.com/Shibil-Basith/nginx-role/archive/main.tar.gz
  name: nginx
```
- uruchomienie

`ansible-galaxy install -r requirements.yml -p .`

## Create offline role named apache under roles directory

`cd roles`

`ansible-galaxy init apache`


` vim roles/apache/templates/template.j2`
```
Wellcome to {{ ansible_fqdn }} on {{ ansible_default_ipv4.address }}
```

`vim roles/apache/tasks/main.yml`

```
---
# tasks file for apache
- name: Install httpd package
  ansible.builtin.dnf:
    name: httpd
    state: latest

- name: Start apache
  ansible.builtin.service:
    name: httpd
    state: started
    enabled: yes

- name: Start servivce firewalld
  ansible.builtin.service:
    name: firewalld
    state: restarted
    enabled: yes

- name: add http service in firewalld
  ansible.builtin.firewalld:
    service: http
    state: enabled
    permanent: yes
    immediate: yes

- name: copy template.j2
  ansible.builtin.template:
    src: template.j2
    dest: /var/www/html/index.html
```
`vim apache_role.yml`

```
---
- name: Use apache role
  hosts: dev
  roles:
    - apache
```

## Install Ansible Content Collections

- linki do collection powinny być w zadaniu na egzaminie, tu sa jakies testowe

```
mkdir mycollection
cd mycollection
```
- pobranie do lokalizacji mycollection
```
wget https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/artifacts/infra-aap_utilities-4.0.0.tar.gz
wget https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/artifacts/snagoor-aap_common-1.0.5.tar.gz
```
- installacja wskazanie -p (path) + . bedąc w lokalizacji mycollection/
```
ansible-galaxy collection install infra-aap_utilities-4.0.0.tar.gz -p . --force
ansible-galaxy collection install snagoor-aap_common-1.0.5.tar.gz -p . --force
```


