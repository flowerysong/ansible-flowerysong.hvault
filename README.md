# UNMAINTAINED

This was only ever lightly maintained (I doubt anyone besides my employer
has even used it) but now that we have finished migrating from Vault to OpenBao
I no longer have any reason to maintain this version of the collection.

# HashiCorp Vault Ansible Plugins

This [Ansible](https://www.ansible.com/) collection implements
a number of plugins for interacting with [HashiCorp
Vault](https://vaultproject.io/). A complete set of low-level
operations (read, write, list, and delete) are available, so
functionality which does not yet have a higher-level interface should
still be possible to use. The implementation of high-level interfaces
prioritizes the subset of Vault functionality that I use.

## Dependencies

These plugins use standard Ansible features and require no extra
dependencies on the control node or target.

## Supported Ansible Versions

This collection is tested against the stable-2.18, stable-2.19,
stable-2.20, stable-2.21, and devel branches of ansible-core. Other
versions may or may not work.

## Supported Vault Versions

This collection is tested against Vault 1.14. Other versions may or
may not work.

Some plugin interfaces include features specific to Vault Enterprise,
but no attempts are made to test that functionality.

## Where's the Documentation?

Documentation is not yet being built. If you have the collection
installed you can access each plugin's documentation via the
ansible-doc command, e.g. `ansible-doc flowerysong.hvault.engine` or
`ansible-doc -t lookup flowerysong.hvault.read`
