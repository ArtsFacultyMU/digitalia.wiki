1. Install Islandora: 
   1. Clone the actual playbook from [https://github.com/Islandora-Devops/islandora-playbook.git](https://github.com/Islandora-Devops/islandora-playbook.git)
   1. Change to the islandora-playbook dir and run: `cp -r inventory/vagrant inventory/production`
   1. Clone this repository [https://github.com/ArtsFacultyMU/digitalia.git](https://github.com/ArtsFacultyMU/digitalia.git)
   1. Copy the digitalia/maintenance/remote-install to /tmp
   1. Edit the /tmp/remote-install/islandora-remote-setup shell script and set up necessary variables.
   1. Run `./islandora-remote-setup`
   1. Change to islandora-playbook dir and run `ansible-galaxy install -r requirements.yml`
   1. `sed -i "s/\(login_.*\)/#\1/" roles/internal/Islandora-Devops.fcrepo/tasks/db-mysql.yml` (this corrects a known bug)
   1. `ansible-playbook -i inventory/production playbook.yml -e "islandora_distro=ubuntu/focal64"` (this step may take up to 30 minutes)

1. Move neccessary files to a server (for securing Drupal etc.)
   1. Change back to digitalia/maintenance and run `./build_initial_distrib`
   1. Copy archive to server `scp distrib.tar.bz2 root@<server>:`

1. Finalize installation (securing Drupal, set up permissions etc.) **on the server side** 
   1. `cd /root/ && tar -jxvf distrib.tar.bz2`
   1. `cd  /root/distrib/ &&  ./islandora-security-setup [devel|production]`
   1. Check and set crontab files for both _root_ and _islandora_ users, the templates can be found at _/root/distrib/islandora-[root|islandora]-crontab_ (e. g. `cat islandora-root-crontab | crontab -` and `cat islandora-islandora-crontab | crontab -u islandora -`) 
