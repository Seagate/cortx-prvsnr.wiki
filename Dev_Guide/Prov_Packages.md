**Clone the ees-prvsnr repo**
```
$ mkdir -p /opt/seagate
$ cd /opt/seagate
$ git clone ssh://git@gitlab.mero.colo.seagate.com:6022/eos/provisioner/ees-prvsnr.git
```

**Generate rpm packaging for EOS provisioner**

* **RPM package for Provisioner CLI -**

Run the shell script to generate the rpm for provisioner cli
`[root@eosnode-1 ees-prvsnr]# ./cli/buildrpm.sh`

The Provisioner CLI rpm will be generated at - `/root/rpmbuild`

To install the cli rpm -
`[root@eosnode-1 ~]# rpm -i RPMS/x86_64/eos-prvsnr-cli-1.0.0-1_git355a5d1_el7.x86_64.rpm     `

After installation eos-prvsnr folder is created inside `/opt/seagate`

Verify that the files are present as mentioned in the `%files` at `ees-prvsnr/cli/eos-prvsnr-cli.spec` file - 

```
[root@eosnode-1 ~]# ls /opt/seagate/eos-prvsnr/cli/
bootstrap-eos  configure-eos  deploy-eos  destroy-eos  setup-provisioner  start-eos  stop-eos  update-eos
```

```
%files
# %config(noreplace) /opt/seagate/eos-prvsnr/cli/%{name}.yaml

/opt/seagate/eos-prvsnr/cli/setup-provisioner
/opt/seagate/eos-prvsnr/cli/configure-eos
/opt/seagate/eos-prvsnr/cli/deploy-eos
/opt/seagate/eos-prvsnr/cli/bootstrap-eos
/opt/seagate/eos-prvsnr/cli/start-eos
/opt/seagate/eos-prvsnr/cli/stop-eos
/opt/seagate/eos-prvsnr/cli/update-eos
/opt/seagate/eos-prvsnr/cli/destroy-eos
```

* **RPM package for ees-prvsnr -**  
Run these commands - 
```
[root@eosnode-1 ~]# yum install -y salt-ssh
[root@eosnode-1 ~]# yum install -y salt-syndic
[root@eosnode-1 ~]# yum install -y salt-master
```


Run the shell script to generate the rpm for ees-prvsnr
`[root@eosnode-1 ees-prvsnr]# ./rpms/buildrpm.sh`


The ees-prvsnr rpm will be generated at - `/root/rpmbuild`

To install the rpm -

`[root@eosnode-1 ~]# rpm -i eos-prvsnr-1.0.0-1_git355a5d1_el7.x86_64.rpm`

After installation `eos-prvsnr` folder is created inside `/opt/seagate`

Verify that the files are present as mentioned in the `%files` at `ees-prvsnr/rpms/eos-prvsnr.spec` file - 

```
[root@eosnode-1 ~]# ls /opt/seagate/eos-prvsnr/
cli  files  pillar  srv  utils
```

```
%files
# %config(noreplace) /opt/seagate/eos-prvsnr/%{name}.yaml

/opt/seagate/eos-prvsnr/files
/opt/seagate/eos-prvsnr/pillar
/opt/seagate/eos-prvsnr/srv
/opt/seagate/eos-prvsnr/utils
```

Then to install the ees stack we would be changing the file path in `/etc/salt/minion`.

```
pillar_roots:
  base:
    - /opt/seagate/eos-prvsnr/pillar
```

```
file_roots:
  base:
    - /opt/seagate/eos-prvsnr/srv
```

Then to setup EES stack - 
`salt-call state.highstate` followed by `salt-call state.apply components.post_setup`