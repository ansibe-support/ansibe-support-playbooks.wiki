```sh 
ansible testapp -m shell -a "pwd" --private-key=/root/ansible-key.pem -u ec2-user -i hosts.ini
```


```sh
[testapp]
ec2-34-238-171-252.compute-1.amazonaws.com
```

> How to run Add-hoc Commands using sudo privileges
```sh
 ansible testapp -m shell -a "yum install httpd -y" --private-key=ansible-key.pem -u ec2-user -i hosts.ini  --become 
```