# Installation issues

## Problem Downloading Package:
If you are having problem downloading packages while installation please check the following.

1. Check your Ubuntu version. Write command `lsb_release -a`   in terminal. It will give you the release version. BEMOSSx needs versoion 16.04 or higher to operate. If it is lower than that; reinstall 16.04 using the instruction given at [Home](https://github.com/BEMControls/BEMOSSx/wiki)

# Log In issues

## IP Address changing
If your IP address changes you need to redo the following steps. IP address changes if you do not have a fixed IP and use WiFi.
1. Go to the BEMOSSx folder and open both  **parent_ip.txt**  and **machine_ip.txt**  file. Delete the previous IP and write down the new IP. Save both files.
2. In the BEMOSSx folder; change the IP in **multinode_data.json** to your new IP (keep the port same as in the json file). Save the file.
3. In the BEMOSSx folder  change the IP in **cassandra_settings.txt**   set the new IP as **rpc_address; listen_address and seeds** . Save the file.
4. Open the config files through **start_BEMOSS_GUI.sh** in the GUI folder of BEMOSSx. This was done during post installation.Check whether you have removed    **'#'**  in front of the line 59 and set  **'*'**  in **postgresql.conf** file

   

5.  In the same window check the config files **pg_hba.conf.** You need to change the IP there with the new IP. Supppose your new IP is  192.168.1.16. Change the **pg_hba.conf** file in the following way in line 90

  #IPv4  local connections

host   all      all       127.0.0.1/32          md5


host      all      all        192.168.1.16/32       md5

# Finding Device issues

1. If you can not find your local devices; check the network setting in **ORACLE VM**. Change the setting of **Attached to** to **Bridged Adapter** and select your package name and save

![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/af.png)

2. If your page is getting stuck at finding device; please write down the following command `./reinitialize.sh` at BEMOSSx folder. And give username  **admin**    and other requirements as asked. This will reset your database. Restart Ubuntu and restart BEMOSSx
![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/1.png)
![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/2.png)
