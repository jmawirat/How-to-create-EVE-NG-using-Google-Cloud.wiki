Welcome to the How-to-create-EVE-NG-using-Google-Cloud wiki!

**How to create EVE-NG using Google Cloud Part 1/4**

Step 1: Login to gcloud.com

Step 2: Enter the following commands to create a nested vm capable disk 

Command:

`gcloud compute images create network-lab-image --source-image-project=ubuntu-os-cloud --source-image-family=ubuntu-1604-lts --licenses="https://www.google.com/compute/v1/projects/vm-options/global/licenses/enable-vmx"`


**How to create EVE-NG using Google Cloud Part 2/4**

Step 1: Edit SSH Configuration

vim /etc/ssh/sshd_config

Step 2: Edit hostname 

vim /etc/hostname

Step 3: Edit host file

vim /etc/hosts

Step 4: Update Grub

`sed -i -e 's/GRUB_CMDLINE_LINUX_DEFAULT=.*/GRUB_CMDLINE_LINUX_DEFAULT="net.ifnames=0 noquiet"/' /etc/default/grub`

`update-grub`

Step 5: Edit password. Enter the password you desire.

**How to create EVE-NG using Google Cloud Part 3/4**

`wget -O - http://www.eve-ng.net/repo/install-eve.sh | bash -i`