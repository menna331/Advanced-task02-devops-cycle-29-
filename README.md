# Advanced-task02-devops-cycle-29-
Firewall Management with Firewalld
## Environment

| Item | Value |
|---|---|
| Ubuntu node | VM `devops-vm` (Parts 1-6, Part 8, Final Challenge) |
| RHEL-family node | Rocky Linux VM (Part 7) |
| Firewall tool | firewalld (`firewall-cmd`) |
| Active zone (Ubuntu) | `public` |
| Interface (Ubuntu) | `ens33` |
## Final Result
| Policy | Value |
|---|---|
| Allowed services | `ssh`, `http`, `https` |
| Allowed ports | `8080/tcp` |
| Persistence | Rules added with `--permanent` and applied with `--reload` |
### Installation and service state
```bash
dpkg -s firewalld
sudo apt update && sudo apt install firewalld -y
sudo systemctl status firewalld
```
### Zones
```bash
sudo firewall-cmd --get-zones
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```
### Runtime rules
```bash
sudo firewall-cmd --add-service=http
sudo firewall-cmd --query-service=http
sudo firewall-cmd --add-port=8080/tcp
sudo firewall-cmd --remove-service=http
```
### Permanent rules
```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```
### Final Challenge
```bash
sudo firewall-cmd --permanent --add-service=ssh --add-service=http --add-service=https
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
sudo firewall-cmd --list-ports
```
## Repository Structure

```
firewalld-case-study/
├── README.md
├── solution.pdf
└── screenshots/
    ├── ubuntu/
    └── rhel/
```
