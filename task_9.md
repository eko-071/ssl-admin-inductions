# Task 9

## Ansible Automation in Dockerized Lab Environment

### Dockerfiles

Created a working directory for the lab and set up two Dockerfiles; one for the control container and one for the targets.

**Control container** (`control/Dockerfile`):
```dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install ansible

WORKDIR /ansible
CMD ["tail", "-f", "/dev/null"]
```

**Target container** (`target/Dockerfile`):
```dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install openssh-server

RUN mkdir /run/sshd

CMD ["/usr/sbin/sshd", "-D"]
```

Built both images:
```bash
sudo docker build -t ansible-control ./control
sudo docker build -t ansible-target ./target
```

---

### Setting Up the Lab

Created a Docker network and ran three containers on it:
```bash
sudo docker network create ansible-net

sudo docker run -d --name control --network ansible-net ansible-control
sudo docker run -d --name target1 --network ansible-net ansible-target
sudo docker run -d --name target2 --network ansible-net ansible-target
```

Verified all three were running:
```bash
sudo docker ps
```

---

### SSH Key Authentication

Generated an SSH keypair inside the control container and copied the public key to both targets:

```bash
sudo docker exec control ssh-keygen -t ed25519 -f /root/.ssh/id_ed25519 -N ""

PUBKEY=$(sudo docker exec control cat /root/.ssh/id_ed25519.pub)

sudo docker exec target1 bash -c "mkdir -p /root/.ssh && echo '$PUBKEY' >> /root/.ssh/authorized_keys && chmod 700 /root/.ssh && chmod 600 /root/.ssh/authorized_keys"

sudo docker exec target2 bash -c "mkdir -p /root/.ssh && echo '$PUBKEY' >> /root/.ssh/authorized_keys && chmod 700 /root/.ssh && chmod 600 /root/.ssh/authorized_keys"
```

Tested SSH from control to both targets:
```bash
sudo docker exec control ssh -o StrictHostKeyChecking=no root@target1 echo "ssh works"
sudo docker exec control ssh -o StrictHostKeyChecking=no root@target2 echo "sshs works"
```

---

### Inventory and Basic Playbook

Created the inventory file and basic playbook on the VM and copied them into the control container:

```bash
vim inventory.ini
```
```ini
[targets]
target1
target2
```

```bash
vim basic.yml
```
```yaml
---
- name: Basic checks
  hosts: targets

  tasks:
    - name: Ping targets
      ping:

    - name: Check disk space
      command: df -h
      register: disk_space

    - name: Show disk space
      debug:
        msg: "{{ disk_space.stdout }}"

    - name: Show uptime
      command: uptime
      register: uptime_output

    - name: Display uptime
      debug:
        msg: "{{ uptime_output.stdout }}"
```

```bash
sudo docker cp inventory.ini control:/ansible/inventory.ini
sudo docker cp basic.yml control:/ansible/basic.yml
```

Ran the playbook:
```bash
sudo docker exec control ansible-playbook -i /ansible/inventory.ini /ansible/basic.yml
```

---

### Lab Configuration Playbook

```bash
vim lab_config.yml
```
```yaml
---
- name: Lab Configuration
  hosts: targets
  vars:
    # Packages to install
    packages:
      - python3
      - git
      - vim
      - htop
      - curl
      - wget
      - tmux

    bash_aliases:
      - alias ll='ls -alF'
      - alias la='ls -A'
      - alias l='ls -l'

  tasks:
    # Software Installation
    - name: Install packages
      apt:
        name: "{{ packages }}"
        state: present

    # Bash aliases for all users
    - name: Configure bash aliases
      lineinfile:
        path: /root/.bashrc
        line: "{{ item }}"
        state: present
      loop: "{{ bash_aliases }}"

    # Vim configuration
    - name: Configure vim settings
      copy:
        dest: /root/.vimrc
        content: |
          syntax on
          set number
          set tabstop=4
          set autoindent

    # Security policies - file permissions
    - name: Set secure permissions on /etc/passwd
      file:
        path: /etc/passwd
        mode: '0644'
        owner: root
        group: root

    - name: Set secure permissions on /etc/shadow
      file:
        path: /etc/shadow
        mode: '0640'
        owner: root
        group: root
```

```bash
sudo docker cp lab_config.yml control:/ansible/lab_config.yml
```

Due to memory constraints on the VM, it kept failing when I ran the playbook. So I ran it on each target separately instead:
```bash
sudo docker exec control ansible-playbook -i /ansible/inventory.ini /ansible/lab_config.yml --limit target1
sudo docker exec control ansible-playbook -i /ansible/inventory.ini /ansible/lab_config.yml --limit target2
```