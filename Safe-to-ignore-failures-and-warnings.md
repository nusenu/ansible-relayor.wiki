It is safe to ignore the following warnings or error messages:
- https://github.com/nusenu/ansible-relayor/issues/101
- the following task is expected to fail (most of the times): "Ensure the maintainer's generator is disabled (Debian 8 only)" 
- warning about failed task "Check if /etc/resolv.conf contains any Google DNS servers (Exits only)"
- "Failed to execute /lib/systemd/system-generators/tor-generator: Permission denied"
- "/lib/systemd/system-generators/tor-generator failed with error code 1."
- [warning](https://github.com/nusenu/ansible-relayor/issues/61) about missing master key 

```[warn] No key found in .../keys/ed25519_master_id_secret_key or
.../keys/ed25519_master_id_public_key.
[warn] Master public key was absent; inferring from public key in
signing certificate and saving to disk.```