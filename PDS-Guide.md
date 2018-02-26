Ecos0041 and Ecos0017 each have a Jenkins job named "PDS_links" which monitors the status of the PDS tool urls. These jobs are configured to be run every hour. In case any of the PDS link is down, the job will fail and a notification sent onto the slack channel.

The PDS tool is hosted on docker containers on VMs.
We have 2 running setups of PDS:

|    PDS		 |				URL			 			 |			VM				 |		Container name          |
| -------------- |  ------------------------------------ | ------------------------- | ---------------------------- |
|  External PDS  |	 http://148.100.110.182:80/pds/ 	 |	148.100.110.182	         |                              |
|				 |                                       |                           |                              |
|  Internal PDS  |	http://pds.pok.stglabs.ibm.com/pds	 |	ecos0044 (9.47.71.241) & |	pds_live_internal_prod_v143 |
|				 |										 |	ecos0042 (9.47.69.130)	 |	pds_live_internal_prod_v143 |


Steps to be taken if the Jenkins Job fails
1. Check the log for the Jenkins Job to know which of the PDS link is down.
    The PDS link may be down due to any of the following reasons:
    1. The VM hosting the docker container for PDS is down.
    2. The docker services on the VM are down.
    3. The docker container hosting the PDS is down.
    4. The apache services in the docker container hosting the PDS is down.

2. Once the link is known, perform the following actions:
   *  Check if the VM is accessible. If it is not, contact your system administrator to get the VM up.
   *  If the VM is up, check if the docker services are running on it using command `service docker status`.
      If the docker service is down, start it using the command `sudo service docker start` and then verify its status using `service docker status`.
  *   If the docker service is up, check if the docker container is up, use command `docker ps ` to see the list of running containers. In case the docker container is down, perform the following steps:
      1. start the container using command `sudo docker start <container_name>`
      2. Once the container is up, attach to it using `sudo docker attach <container_name>`
      3. Start apache service using command `apachectl restart`
      4. Check if apache services are running using `ps -axf | grep apache2`
  *   If the docker container is up, check if the apache service is up, using command `ps -axf | grep apache2`. In case the apache service is down, perform the following steps:
      1. Attach to the container using `sudo docker attach <container_name>`
      2. Start apache service using command `apachectl restart`
      3. Check if apache services are running using `ps -axf | grep apache2`
   

2. clear the PDS stats cache and restart PDS

   stop apache services
   in /opt/PDS/stats delete pdslog.db
   and delete pds_access.log
   start apache


3. updation of datafiles
/opt/PDS/distro_data
Alpine_3_6_Package_List.json  RHEL_7_2_Package_List.json         SUSE_Package_Hub_SLES_12_SP3.json                      Ubuntu_16_04_Package_List.json
Debian_9_0_Package_List.json  RHEL_7_3_Package_List.json         Suse_Linux_Enterprise_Server_11_SP4_Package_List.json  Ubuntu_17_04_Package_List.json
Fedora_25_Package_List.json   RHEL_7_4_Package_List.json         Suse_Linux_Enterprise_Server_12_SP1_Package_List.json  Ubuntu_17_10_Package_List.json
RHEL_6_9_Package_List.json    SUSE_Package_Hub_SLES_12_SP1.json  Suse_Linux_Enterprise_Server_12_SP2_Package_List.json  cached_data.json
RHEL_7_1_Package_List.json    SUSE_Package_Hub_SLES_12_SP2.json  Suse_Linux_Enterprise_Server_12_SP3_Package_List.json


https://github.com/ketank-new/PDS/blob/master/docs/Adding_new_distros.md
https://github.com/preetikhorjuvenkar/PSL-LinuxPorting/wiki/PDS-Guide 
