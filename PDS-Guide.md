Ecos0041 and Ecos0017 each have a Jenkins job named "PDS_links" which monitors the status of the PDS tool urls. These jobs are configured to be run every hour. In case any of the PDS link is down, the job will fail and a notification sent onto the slack channel.

The PDS tool is hosted on docker containers on VMs.
We have 2 running setups of PDS:

|    PDS		 |				URL			 			 |			VM				 |		Container name          |
| -------------- |  ------------------------------------ | ------------------------- | ---------------------------- |
|  External PDS  |	 http://148.100.110.182:80/pds/ 	 |	148.100.110.182	         |                              |
|				 |                                       |                           |                              |
|  Internal PDS  |	http://pds.pok.stglabs.ibm.com/pds	 |	ecos0044 (9.47.71.241) & |	pds_live_internal_prod_v143 |
|				 |										 |	ecos0042 (9.47.69.130)	 |	pds_live_internal_prod_v143 |


# Steps to be taken if the Jenkins Job fails
1. Check the log for the failed Jenkins Job to know which of the PDS link is down.
    The PDS link may be down due to any of the following reasons:
    1. The VM hosting the docker container for PDS is down.
    2. The docker services on the VM are down.
    3. The docker container hosting the PDS is down.
    4. The apache services in the docker container hosting the PDS is down.

2. Once the link is known, perform the following actions:
   1.  Check if the VM is accessible. If it is not, 
        *  contact your system administrator to get the VM up. 
        *  Then perform the steps ii and iii.
   2.  Check if the docker services are running on the VM using command `service docker status`.
      If the docker service is down:
        *  Start the docker service using command `sudo service docker start`
        *  Verify its status using `service docker status` 
        *  Perform the step iii.
   3.   Check if the docker container is up. Use command `docker ps ` to see the list of running containers. In case the docker container is down, perform the following steps:
        *  Start the container using command `sudo docker start <container_name>`
        *  Once the container is up, attach to it using `sudo docker attach <container_name>`
        *  Start apache service using command `apachectl restart`
        *  Check if apache services are running using `ps -axf | grep apache2`
   4.   Check if the apache service is up, using command `ps -axf | grep apache2`. In case the apache service is down, perform the following steps:
         * Attach to the container using `sudo docker attach <container_name>`
         * Start apache service using command `apachectl restart`
         * Check if apache services are running using `ps -axf | grep apache2`
   

# Steps to delete the PDS stats cache and restart PDS
   In order to delete the internal PDS stats cache, perform the following steps:
   * Stop apache services using command `apachectl stop`. Check the status using command `apachectl status`
   * Delete the file `pdslog.db` from `/opt/PDS/stats`.
   * Delete the log file `pds_access.log` from `/opt/PDS/logs`.
   * Start apache service using command `apachectl restart`
   * Check if apache services are running using `ps -axf | grep apache2`   
