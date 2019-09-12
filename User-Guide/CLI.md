[[_TOC_]]

# setup-provisioner
`TODO`
# configure-eos
`TODO`
# deploy-eos

Installs EOS stack and configures eos services either on remote host or locally.

By default performs singlenode (masterless) SaltStack configuration. Use '--cluster' to switch to cluster mode. Note: in cluster mode the host is expected to be a salt master.

Please, use `--help` for more details regarding options

## Examples

Install EOS stack locally for single node

```bash
$ deploy-eos
```

Install EOS stack locally for cluster (local host is supposed to be a primary)

```bash
$ deploy-eos -c
```

Install EOS stack remotely for single node with IP `1.2.3.4` and user `root`:

```bash
$ deploy-eos -r root@1.2.3.4
```




# bootsrap-eos
`TODO`