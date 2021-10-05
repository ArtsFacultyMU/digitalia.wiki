The template server _UVT\UVT-provoz\FF\ubuntu-for-islandora_ in the university VMware infrastructure is used to create the new server. This template includes some basic settings (firewall, ssh keys, ...) and is ready for [Islandora installation via Ansible](https://islandora.github.io/documentation/installation/playbook/) (remote install). 

1. Ask CIT FF for cloning the UVT\UVT-provoz\FF\ubuntu-for-islandora server to the new one (specify the domain name). CIT FF send notification (including IP address etc.) as soon as the new server is ready.

1. Change the server hostname and set up firewall. Following the guide [move_initial_distrib.txt](maintenance/docs/move_initial_distrib.txt). (Ansible playbook will be ready soon.)

1. Install the Islandora: 
   1. Clone the actual playbook from [https://github.com/Islandora-Devops/islandora-playbook.git](https://github.com/Islandora-Devops/islandora-playbook.git)
   1. Change to the islandora-playbook dir and run: `cp -r inventory/vagrant inventory/production`
   1. Clone this repository [https://github.com/ArtsFacultyMU/digitalia.git](https://github.com/ArtsFacultyMU/digitalia.git)
   1. Copy the digitalia/maintenance/remote-install to /tmp
   1. Edit the /tmp/remote-install/islandora-remote-setup shell script and set up necessary variables.
   1. Run `./islandora-remote-setup`
   1. Change to islandora-playbook dir and run `ansible-galaxy install -r requirements.yml`
   1. `sed -i "s/\(login_.*\)/#\1/" roles/external/Islandora-Devops.fcrepo/tasks/db-mysql.yml` (this corrects a known bug)
   1. `ansible-playbook -i inventory/production playbook.yml -e "islandora_distro=ubuntu/bionic64"` (this step may take up to 30 minutes)

1. Move neccessary files to server (for securing Drupal etc.)
   1. Change back to digitalia/maintenance and run `./build_initial_distrib`
   1. Copy archive to server `scp distrib.tar.bz2 root@<server>`

1. Finalize installation (securing Drupal, set up permissions etc.) **on the server side** 
   1. `cd /root/ && tar -jxvf distrib.tar.bz2`
   1. `cd  /root/distrib/ &&  ./islandora-security-setup [devel|production]`
   1. Check and set crontab files for both _root_ and _islandora_ users, the templates can be found at _/root/distrib/islandora-[root|islandora]-crontab_ (e. g. `cat islandora-root-crontab | crontab -` and `cat islandora-islandora-crontab | crontab -u islandora -`) 

1. Optional steps (recommended for a production server)
   1. Set up Bacula backup process (see [https://it.muni.cz/sluzby/zalohovani-bacula](https://it.muni.cz/sluzby/zalohovani-bacula) or contact helpdesk@ics.muni.cz)
      1. `aptitude install bacula-client bacula-console`
      1. See the _distrib/bacula-fd.conf_ and _distrib/bconsole.conf_
   1. Set up Tripwire (see distrib/twpol.txt for an policy example including rules for Islandora dirs and files)
   1. Set CIT FF for setting up Nagios checking
   1. Put the server under automatic maintenance. By default:
      1. All system mail reports like Logwatch are sent to kic_admins
      1. All servers have _unattended-upgrades_ switched on by default.