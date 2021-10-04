# Setting up new server

The template server _UVT\UVT-provoz\FF\ubuntu-for-islandora_ in the university VMware infrastructure is used to create the new server. This template includes some basic settings (firewall, ssh keys, ...) and is ready for [Islandora installation via Ansible](https://islandora.github.io/documentation/installation/playbook/) (remote install). 

1. Ask CIT FF for cloning the UVT\UVT-provoz\FF\ubuntu-for-islandora server to the new one (specify the domain name). CIT FF send notification (including IP address etc.) as soon as the new server is ready.

1. Change the server hostname and set up firewall. Following the guide [move_initial_distrib.txt](maintenance/docs/move_initial_distrib.txt). (Ansible playbook will be ready soon.)

1. Install the Islandora: 
   1. Clone the actual playbook from [https://github.com/Islandora-Devops/islandora-playbook.git](https://github.com/Islandora-Devops/islandora-playbook.git)
   1. Change to the islandora-playbook dir and run: `cp -r inventory/vagrant inventory/production`
   1. Clone this repository [https://github.com/ArtsFacultyMU/digitalia.git](https://github.com/ArtsFacultyMU/digitalia.git)
   1. Copy the maintenance/remote-install to /tmp
   1. Edit the /tmp/remote-install/islandora-remote-setup shell script and set up necessary variables.
   1. Run `./islandora-remote-setup`
   1. Change to islandora-playbook dir and run `ansible-galaxy install -r requirements.yml`
   1. `sed -i "s/\(login_.*\)/#\1/" roles/external/Islandora-Devops.fcrepo/tasks/db-mysql.yml`
   1. `ansible-playbook -i inventory/production playbook.yml -e "islandora_distro=ubuntu/bionic64"` (this step may take up to 30 minutes)

1. Finalize server (securing Drupal etc.)
   1. ...


