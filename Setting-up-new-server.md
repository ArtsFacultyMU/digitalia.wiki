# Setting up new server

The template server _UVT\UVT-provoz\FF\ubuntu-for-islandora_ in the university VMware infrastructure is used to create the new server. This template includes some basic settings (firewall, ssh keys, ...) and is ready for [Islandora installation via Ansible](https://islandora.github.io/documentation/installation/playbook/) (remote install). 

1. Ask CIT FF for cloning the UVT\UVT-provoz\FF\ubuntu-for-islandora server to the new one (specify the domain name). CIT FF send notification (including IP address etc.) as soon as the new server is ready.

2. Change the server hostname and set up firewall. Following the guide [move_initial_distrib.txt](maintenance/docs/move_initial_distrib.txt). (Ansible playbook will be ready soon.)

3. Install the Islandora. 
  a. Clone the actual playbook from [https://github.com/Islandora-Devops/islandora-playbook.git](https://github.com/Islandora-Devops/islandora-playbook.git)
  b. Clone this repository.

