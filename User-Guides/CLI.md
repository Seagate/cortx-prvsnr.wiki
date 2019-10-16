[[_TOC_]]

# setup-provisioner
`TODO`
# configure-eos
Configures eos services either on remote host or locally for a component among {cluster,eoscore,haproxy,release,s3client,s3server,sspl}

## Usage Examples

Please, use `--help` for more details regarding possible options.

Shows file for the specified component locally.
```shell
$ configure-eos component --show-file-format
```

Shows file for the specified component remotely.
```shell
$ configure-eos component --show-file-format --remote user@IP
```

Updates the pillar file for the specified component locally with the filepath specified.
```shell
$ configure-eos component --file file_path
```

Updates the pillar file for the specified component remotely with the filepath specified.
```shell
$ configure-eos component --file file_path --remote user@IP
```

If you have to deal with a set of hosts, ssh keys and any other ssh parameters it's more convenient to use ssh config file. Either put parameters to `~/.ssh/config` or use custom ssh config file, e.g. `./ssh_config`:

```shell
$ configure-eos component --show-file-format -F ./ssh_config -r eosnode-1
```

It is also possible to use `sudo` for remote or local installation commands:

```shell
$ configure-eos component --show-file-format --sudo -F ./ssh_config -r eosnode-1
```

# deploy-eos

Installs EOS stack and configures eos services either on remote host or locally.

By default performs singlenode (masterless) SaltStack configuration. Use `--cluster` to switch to cluster mode.
**Note**: in cluster mode the host is expected to be a salt master.

## Usage Examples

Please, use `--help` for more details regarding possible options.

Install EOS stack locally for single node

```shell
$ deploy-eos
```

Install EOS stack locally for cluster (local host is supposed to be a primary)

```shell
$ deploy-eos -c
```

Install EOS stack remotely for single node with IP `1.2.3.4` and user `root`:

```shell
$ deploy-eos -r root@1.2.3.4
```

If you have to deal with a set of hosts, ssh keys and any other ssh parameters it's more convenient to use ssh config file. Either put parameters to `~/.ssh/config` or use custom ssh config file, e.g. `./ssh_config`:

```shell
$ deploy-eos -F ./ssh_config -r eosnode-1
```

It is also possible to use `sudo` for remote or local installation commands:

```shell
$ deploy-eos --sudo -F ./ssh_config -r eosnode-1
```


# bootsrap-eos

Initializes EOS services either on remote host or locally.

By default performs singlenode (masterless) SaltStack configuration. Use `--cluster` to switch to cluster mode.
**Note**: in cluster mode the host is expected to be a salt master.

As it has similar cli API as [deploy-eos](#deploy-eos) please refer to the latter for usage examples.


# start-eos

starts all services for each component in EOS stack or restarts (if `--restart` flag specified) along with mero cluster either on remote host or locally.


## Usage Examples

Please, use `--help` for more details regarding possible options.

starts all services locally for single node

```shell
$ start-eos
```

Restarts all services locally for single node

```shell
$ start-eos --restart 
```

starts all services locally for remote node

```shell
$ start-eos --remote root@ip
```

Restarts all services locally for remote node

```shell
$ start-eos --restart --remote root@ip
```

If you have to deal with a set of hosts, ssh keys and any other ssh parameters it's more convenient to use ssh config file. Either put parameters to `~/.ssh/config` or use custom ssh config file, e.g. `./ssh_config`:

```shell
$ start-eos -F ./ssh_config -r eosnode-1
```

It is also possible to use `sudo` for remote or local installation commands:

```shell
$ start-eos --sudo -F ./ssh_config -r eosnode-1
```

# stop-eos

stops all services for each component in EOS stack along with mero cluster either on remote host or locally.


## Usage Examples

Please, use `--help` for more details regarding possible options.

stops all services locally for single node

```shell
$ stop-eos
```

stops all services locally for remote node

```shell
$ stop-eos --remote root@ip
```

If you have to deal with a set of hosts, ssh keys and any other ssh parameters it's more convenient to use ssh config file. Either put parameters to `~/.ssh/config` or use custom ssh config file, e.g. `./ssh_config`:

```shell
$ stop-eos -F ./ssh_config -r eosnode-1
```

It is also possible to use `sudo` for remote or local installation commands:

```shell
$ stop-eos --sudo -F ./ssh_config -r eosnode-1
```
