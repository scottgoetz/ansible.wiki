1. Generate SSH Keys and password hash for unprivileged user
1. Review all playbooks and update variables with current info on hand (SSH key location, password hash, whitelist IPs, etc.)
1. Run secureSetup.yml on Core Server (server that GoPhish is installed on), Web Redirector, and Mail Server
1. Setup DNS records. Due to the nature of how letsencrypt is configured to generate the SSL cert when using sub domains, each sub domain A record should initially point to the Web Redirector IP address. Otherwise, letsencrypt will throw an error.
1. Update and verify webRedirector.yml variables
1. Run webRedirector.yml on Web Redirector
1. Update and verify mailServer.yml variables
1. Run mailServer.yml on Mail Server
1. Configure DNS records using info generated from mailServer.yml
1. Configure GoPhish before building
1. Update and verify GoPhish.yml/GhostPhish.yml variables
1. Run GoPhish.yml/GhostPhish.yml on Core
1. Update .htaccess on Web Redirector

![compartmentalized gophish](https://github.com/scottgoetz/ansible/blob/master/images/phishing.PNG)