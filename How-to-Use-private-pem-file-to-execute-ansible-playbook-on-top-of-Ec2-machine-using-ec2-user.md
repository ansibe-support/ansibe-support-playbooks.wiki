**#sample playbook.yaml**

``` sh 
playbook.yaml
---
#name: Running on local server
- hosts: testapp
  gather_facts: true
  remote_user: ec2-user
  become: yes
  connection: ssh
  vars:
    listoffiles:
      - file1
      - file2
      - file3
      - file4
      - file5

  tasks:
  - name: create a file
    file:
      path: /tmp/{{ item }}
      state: touch
    loop:
      "{{ listoffiles }}"
    check_mode: no
    register: output
  - name: printing output varisble
    debug:
      var: output.result.dest
  - name: print os disribution
    debug:
      msg: "{{ ansible_distribution }}"
  - name: install nginx using apt
    shell: touch hello.txt
    when:
      - ansible_distribution == "CentOS"

```
> Inventory host file hosts.ini
```sh
**hosts.ini**

[testapp]
ec2-34-238-171-252.compute-1.amazonaws.com ansible_ssh_private_key_file=ansible-key.pem
```
> How to Execute playbook
```sh
ansibe-playbook -i  hosts.ini playbook.yaml
```
