# Pi-hole + Unbound on Docker using Ansible

The ansible script make use of amazing applications (Pi-hole, Unbound, nebula-sync) and install them using few simple commands. 

Why not install them manually? The problem are; 
- Human prone error can occured each times we install them,
- It also required knowledge of linux commands and docker

Ansible approach simplifies IT operations, improves efficiency, reduces manual effort and errors, and makes it easier to deploy and maintain. 

- [Pi-hole](https://pi-hole.net/$0) - Network-wide Ad Blocking
- [Unbound](https://docs.pi-hole.net/guides/dns/unbound/$0) - Validating, recursive, caching DNS resolver, better privacy
- [Nebula-sync](https://github.com/lovelaze/nebula-sync$0) - Sync Pi-holes

All the above applications are running in docker containers, mainly for better isolation, and manaagement.

## Host Prerequisites
Each host is recommended with the following hardware specification, At least two hosts are required.
### Hardware
- Min. 2GB free space, 4GB recommended
- Min. 2GB RAM, 4GB recommended
- SSH service enabled. (sudo apt install openssh-server)
- sudo user

## Install Ansible control computer

### 1. MacOS (Apple Silicon)
``` bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"  # if homebrew not installed
brew install ansible
```

## Securing the environment variables

#### 1. Ansbile Vault

#### Create
-   ansible-vault create group_vars/pihole_hosts/vault.yml
-   enter new vault password and its confirmation
-   Type a colon (:) to enter Command-line mode, followed by wq (which stands for "write" and "quit")
-   FTLCONF_webserver_api_password: "PassWorld!!"

#### Update
- ansible-vault edit <filename>.yml


## 1. Install and configure Pi-hole and Unbound
```
ansible-playbook -i inventory.yaml setup.yaml --ask-pass --ask-become-pass --ask-vault-pass
```
- --ask-pass - ask host user's password
- --ask-become-pass - ask sudo user's password
- --ask-vault-pass - ask ansible vault's password


## 2. Install and configure Nebula-Sync
``` bash
ansible-playbook -i inventory.yaml sync.yaml --ask-pass --ask-become-pass --ask-vault-pass
```

### Playbook Roles
By making use of roles, we can shared tasks across multiple playbooks

``` bash
roles:
- bootstrap
- updates
- python
- docker
- docker-network
- docker-container
```

## Generic Docker Role (tasks)
- Create etc docker volume directory
- Copy docker compose file
- Deploy application using docker compose

### Example of deploying Pi-hole.
We loop each the docker compose in Generic Docker Role. We also need to copy docker compose file corresponding to the Docker Role folder.
``` bash
docker_containers_to_deploy:
  - name: "pihole"
    network: "pi_network"
```

``` bash
- name: Create etc docker volume directory
  ansible.builtin.file:
    path: "/etc/{{docker.name}}"
    state: directory
    mode: "755"
  loop: "{{docker_containers_to_deploy}}"
  loop_control:
    loop_var: docker

- name: Copy docker compose file
  ansible.builtin.template:
    src: "../docker-compose/{{ docker.name }}/docker-compose.yml.j2"
    dest: "/etc/{{docker.name}}/docker-compose.yml"
  loop: "{{docker_containers_to_deploy}}"
  loop_control:
    loop_var: docker

- name: Deploy application using docker compose
  community.docker.docker_compose_v2:
    project_src: /etc/{{docker.name}}
    state: present
  loop: "{{docker_containers_to_deploy}}"
  loop_control:
    loop_var: docker
```