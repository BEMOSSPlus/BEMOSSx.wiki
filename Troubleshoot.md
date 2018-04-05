# Log In issues

## IP Address changing
If your IP address changes you need to redo the following steps. IP address changes if you do not have a fixed IP and use WiFi.
1. Go to the BEMOSSx folder and open both  **parent_ip.txt**  and **machine_ip.txt**  file. Delete the previous IP and write down the new IP. Save both files.
2. In the BEMOSSx folder; change the IP in **multinode_data.json** to your new IP (keep the port same as in the json file)
3. In the BEMOSSx folder  change the IP in **cassandra_settings.txt**   set the new IP as **rpc_address; listen_address and seeds**
4. Open the config files through **start_BEMOSS_GUI.sh **  in the GUI folder of BEMOSSx. This was during post installation.Check whether you have removed    '#'  in front of the line 59 and set  *    within '  ' in **postgresql.conf** file

   

5.  In the same window check the config files **pg_hba.conf.** You need to change the IP there with the new IP. Supppose your new IP is  192.168.1.16. Change the **pg_hba.conf** file in the following way in line 90

#IPv4  local connections

host    all    all     127.0.0.1/32           md5


host    all    all     192.168.1.16/32     md5


