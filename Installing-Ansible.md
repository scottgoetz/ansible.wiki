1. sudo apt install ansible
2. sudo apt install whois
3. Add Client names and IPs to Ansible "hosts" file:
   * Must match names under the "hosts" area in Ansible scripts: i.e. mail, core, redirector, drone
   * sudo vi /etc/ansible/hosts