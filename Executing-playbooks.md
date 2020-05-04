* Execute playbook without SSH keys (not recommended unless for secrueSetup.yml):
  
  `sudo ansible-playbook --ask-pass -u root secureSetup.yml`
* Execute playbook with SSH keys:
  
  `sudo ansible-playbook -u <Client_unprivileged_user_name> <script_name>.yml --key-file <path/sshkey_rsa> --ask-become-pass`