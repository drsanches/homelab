# Proxmox

## Base settings

**OS**: Proxmox VE 9.2

| Option               | Value            |
|----------------------|------------------|
| Filesystem           | ext4             |
| Disk                 | /dev/sda         |
| Management Interface | nic0             |
| Hostname (FQDN)      | pve.home.arpa    |
| Hostname             | pve              |

## After start

### Home server

1. Unlock ZFS with a password:

  ```shell
  zfs load-key tank/home-server-storage
  ```

2. Mount ZFS

  ```shell
  zfs mount tank/home-server-storage
  ```

3. Check ZFS

  ```shell
  zfs get keystatus,mounted tank/home-server-storage
  ```

4. Run NFS:

  ```shell
  systemctl start nfs-kernel-server
  ```

5. Prepare home-server

### Home automation (only backups)

1. Unlock ZFS with a password:

  ```shell
  zfs load-key tank/home-automation-storage
  ```

2. Mount ZFS

  ```shell
  zfs mount tank/home-automation-storage
  ```

3. Check ZFS

  ```shell
  zfs get keystatus,mounted tank/home-automation-storage
  ```

4. Run NFS:

  ```shell
  systemctl start nfs-kernel-server
  ```

5. Create a backup on home-automation

## Configuration

### Ansible

Run in `ansible` directory.

Base setup after OS installation:

```shell
ansible-playbook \
    -i inventory/proxmox-post-install.yml \
    playbooks/proxmox-post-install.yml
```

**Check ssh connection after post install!**

Then continue:

```shell
ansible-playbook \
    -i inventory/proxmox.yml \
    playbooks/proxmox.yml
```

Setup NFS server as data storage:

**Warning: Do not run if NFS is currently being used by other VMs!**

```shell
ansible-playbook \
    -i inventory/proxmox-storage.yml \
    playbooks/proxmox-storage.yml
```

### Terraform (OpenTofu)

Run in `infra/proxmox` directory:

OpenTofu version: 
```shell
tofu version

#OpenTofu v1.13.1
#on linux_amd64
```

Init:
```shell
tofu init \
  -backend-config="path=path/to/state/proxmox.tfstate"

tofu validate
```

Format:
```shell
tofu fmt
```

Check:
```shell
tofu plan \
  -var-file="path/to/secrets/proxmox.tfvars"
```

Run:
```shell
tofy apply \
  -var-file="path/to/secrets/proxmox.tfvars"
```

## Data Backup

TODO
