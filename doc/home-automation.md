# Home Automation

## Configuration

## Backup

1. Start NFS on the proxmox host

2. Mount NFS (the name and path can be configured)

    ```shell
    sudo systemctl start mnt-storage.mount
    ```

3. Stop Home Assistant

    ```shell
    sudo systemctl stop home-assistant
    ```

4. Run backup

    ```shell
    sudo systemctl start home-assistant-backup
    ```

5. Run Home Assistant

    ```shell
    sudo systemctl start home-assistant
    ```

### Ansible

Run in `ansible` directory:

```shell
ansible-playbook \
    -i inventory/home-automation.yml \
    playbooks/home-automation.yml
```
