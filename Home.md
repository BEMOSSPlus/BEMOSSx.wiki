Welcome to BEMOSSx installation. Please follow the following steps to run BEMOSSx.

# Installing BEMOSSx

1. Install Ubuntu 16.04  or later version by using this link -  [Ubuntu Installation](https://github.com/bemoss/BEMOSS3.5/wiki/Ubuntu-Installation)

2. Update the ubuntu system by typing `$ sudo apt-get update` in the terminal. Then install git by typing `$ sudo apt-get install git` in terminal. Now you can clone BEMOSSx repo.

3. Setup a Github account by going to [Github](https://github.com/). Remember the username and password used. It will be required when you download BEMOSSx repo. (If you are reading this at github, you probably already have created a github account, so you can skip this step). 

4. Clone BEMOSSx repo into your server/laptop/desktop by using the following command in your terminal
`$ git clone -b master https://github.com/BEMControls/BEMOSSx.git` . Provide your Github username and password to clone.

5. Once you have the BEMOSSx folder downloaded use the instruction [BEMOSSx Installation](https://github.com/bemoss/BEMOSS3.5/wiki/Installing-BEMOSS-from-the-Wizard) to complete installation

6. Use the [Post Installation](https://github.com/bemoss/BEMOSS3.5/wiki/Post-Installation-Instruction) link to complete post installation. You can skip optional settings.

7. Reboot and Run BEMOSSx. If you are having issue while installing or while logging in after installing please check the [Troubleshoot](https://github.com/BEMControls/BEMOSSx/wiki/Troubleshoot) page
  
# Creating NEST Virtual Thermostat

1. Go to [NEST account website](https://home.nest.com) and Sign up as a user. You will see no devices there. If you already have a NEST thermostat you can add your device here. Or you can add a virtual NEST by following way. 

![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/NEST.png)


2. Log in to your NEST account at [https://home.nest.com](https://home.nest.com) and keep logged in. Open another window in the browser and go to [https://developers.nest.com/](https://developers.nest.com/) . On the top right corner you will see sign up. Sign up as a developer. Use the same username and password that you used for account creation if asked.
![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/developernest.png)

3. Complete the 5 steps to create developer account. Click on **Create new OAuth Client**  

![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/OAUTHCLIENT.png)


4. fill up the required details. **You can use your IP address as Support URI.**
![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/oauth%20details.png)

5. Below in the same page you will see **THERMOSTAT**.
![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/thermostat.png)

6. Expand the tab and click on the **Check in box** option of **THERMOSTAT READ/WRITE** . A pop box like the image will appear Write in some description. For example you can use this line in the description-   NEST THERMOSTAT OPERATES ACCORDING TO BEMOSSX COMMAND    .  And then click **CREATE PRODUCT** command at below


![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/pop%20up%20thermo.png)


7. Open another window in the same browser and go to [NEST Chrome Extension](https://chrome.google.com/webstore/detail/nest-home-simulator/jmcapoebgeaabepohkchkldlfhchkega?hl=en-US) . Add this extension in your chrome.

8. Now open this extension. You can do this by clicking the same link again [NEST Chrome Extension](https://chrome.google.com/webstore/detail/nest-home-simulator/jmcapoebgeaabepohkchkldlfhchkega/related?hl=en-US) and pressing **LAUNCH APP**

![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/chromeexten.png)

9. It will ask for credentials. Give the username and password that you used for NEST account signup.

![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/chromeauth.png)

10. You will see on the top right Thermostat. Click **ADD THERMOSTAT** once and on the left side you will see a thermostat is being added. 
![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/chrome%20add%20thermo.png)


11. On the right side thermostat will be added. Multiple thermostat can be added.

![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/chrome%20thermo%20added.png)

12. Refresh the page at [NEST Account website](https://home.nest.com) and you will see your virtual thermostat.
![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/FILLUPNEST.png)

# Discovering Virtual NEST and Other cloud devices

1. Log in to your BEMOSSx account and click on **Device Passwords Manager** from the **Discover/Manage** dropdown. Select **NEST** from the dropdown and give the same **username** and **password** that you used for **NEST account**. Click **Submit**.

![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/device%20auth.png)




2. Click **Discover New Device**s at top right and select **Google Nest**  and click **Discover selected Device** below.

![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/device%20discover.png)


3. After finishing discovery go to **Devices** under **Discover/Manage**. You will find your NEST on the pending list. Set the dropdown to **approved** and click  **Save to HVAC controllers button** . This adds the Virtual NEST to BEMOSSx. Now you can control it.


![](https://github.com/BEMControls/BEMOSSx/blob/master/Web_Server/static/images/device%20bemoss%20inti.png)

4. Click Home and click on the HVAC and change the NEST set points. You will see the change in your NEST account thermostat at [https://home.nest.com/](https://home.nest.com/) as well.

