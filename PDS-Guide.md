Ecos0041 and Ecos0017 each have a Jenkins job named "PDS_links" which monitors the status of the PDS tool urls. These jobs are configured to be run every hour. In case any of the PDS link is down, the job will fail and a notification sent to the slack channel.

The PDS tool is hosted on docker containers on VMs.
We have 4 running setups of PDS:
			URL													PDS 						VM						Containers			 
a.  http://148.100.110.182:80/pds/						External PDS - Live			148.100.110.182					TODO
	
b.  http://pds.pok.stglabs.ibm.com/pds					Internal PDS - Live			ecos0044 (9.47.71.241)		pds_live_internal_prod_v143
																						and							and
																					ecos0042 (9.47.69.130)		pds_live_internal_prod_v143
																					
c.  http://ecos0044.pok.stglabs.ibm.com:5001/pds/		External PDS - Staging		ecos0044 (9.47.71.241)		pds_live_external_v143
	
d.  http://ecos0044.pok.stglabs.ibm.com:5000/pds/		Internal PDS - Staging		ecos0044 (9.47.71.241)		pds_live_internal_v143


Steps to be taken if the Jenkins Job fails
1. Check the build log for the Jenkins Job to know which of the PDS link is down.
The PDS link may be down due to the following reason:
a. The VM hosting the docker container for PDS is down.
b. The docker services on the VM are down.
c. The docker container hosting the PDS is down.
d. The apache services in the docker container hosting the PDS is down.

2. Once the link is known, check if the corresponding VM is accessible.

check for PDS is down and how to get it up
2. clear the PDS stats cache and restart PDS
3. updation of datafiles