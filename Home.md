Welcome to BEMOSSx installation. Please follow the following steps to run BEMOSSx.

# Installing BEMOSSx

1. Install Ubuntu 16.04  or later version by using this link -  [Ubuntu Installation](https://github.com/bemoss/BEMOSS3.5/wiki/Ubuntu-Installation)

2. Update the ubuntu system by typing `$ sudo apt-get update` in the terminal. Then install git by typing `$ sudo apt-get install git` in terminal. Now you can clone BEMOSSx repo.

3. Setup a Github account by going to [Github](https://github.com/). Remember the username and password used. It will be required when you download BEMOSSx repo.

4. Clone BEMOSSx repo into your server/laptop/desktop by using the following command in your terminal
`$ git clone -b master https://github.com/BEMControls/BEMOSSx.git` . Provide your Github username and password to clone.

5. Once you have the BEMOSSx folder downloaded use the instruction [BEMOSSx Installation](https://github.com/bemoss/BEMOSS3.5/wiki/Installing-BEMOSS-from-the-Wizard) to complete installation

6. Use the [Post Installation](https://github.com/bemoss/BEMOSS3.5/wiki/Post-Installation-Instruction) link to complete post installation. You can skip optional settings.

7. Reboot and Run BEMOSSx.
 
# Creating NEST Virtual Thermostat

1. Go to [NEST account website](https://home.nest.com) and Sign up as a user. If you already have a NEST thermostat you can add your device here. Or you can add a virtual NEST by following way. 

2. Log in to your NEST account at [https://home.nest.com](https://home.nest.com) and keep logged in. Open another window in the browser and go to [https://developers.nest.com/](https://developers.nest.com/) . On the top right corner you will see sign up. Sign up as a developer. 

3. Click on **Product details** and fill up the required boxes. You can use your IP address as Support URL. Below in the same page you will see **THERMOSTAT**. Expand the tab and click on the **EDIT** option of **THERMOSTAT READ/WRITE** . Write in some description. For example you can use this line-   NEST THERMOSTAT OPERATES ACCORDING TO BEMOSSX COMMAND    .  And then click **CREATE PRODUCT** command at below

4. Open another window in the same browser and go to [NEST Chrome Extension](https://chrome.google.com/webstore/detail/nest-home-simulator/jmcapoebgeaabepohkchkldlfhchkega?hl=en-US) . Add this extension in your chrome.

5. Now open this extension. You can do this by clicking the same link again [NEST Chrome Extension](https://chrome.google.com/webstore/detail/nest-home-simulator/jmcapoebgeaabepohkchkldlfhchkega/related?hl=en-US) and pressing **LAUNCH APP**

6. It will ask for credentials. Give the username and password that you used for NEST account signup.

7. You will see on the top right Thermostat. Click **ADD THERMOSTAT** and on the right side you will see a thermostat is being added. 

8. Refresh the page at [NEST Account website](https://home.nest.com) and you will see your virtual thermostat.

# Discovering Virtual NEST and Other cloud devices

1. Log in to your BEMOSSx account and click on **Device Passwords Manager** from the **Discover/Manage** dropdown.
2. Select **NEST** from the dropdown and give the same **username** and **password** that you used for **NEST account**. Click **Submit**.
<a href="url"><img src="https://github.com/BEMControls/BEMOSSx/blob/master/device%20auth.png" align="left" height="250" width="250" ></a>
3. Click **Discover New Device**s at top right and select **Google Nest**  and click **Discover selected Device** below.
<a href="url"><img src="https://github.com/BEMControls/BEMOSSx/blob/master/device%20discover.png" align="left" height="250" width="250" ></a>

4. After finishing discovery go to **Devices** under **Discover/Manage**. You will find your NEST on the pending list. Set the dropdown to **approved** and click  **Save to HVAC controllers button** . This adds the Virtual NEST to BEMOSSx. Now you can control it.
<a href="url"><img src="https://github.com/BEMControls/BEMOSSx/blob/master/device%20bemoss%20inti.png" align="left" height="250" width="250" ></a>

5. Click Home and click on the HVAC and change the NEST set points. You will see the change in your NEST account thermostat at [https://home.nest.com/](https://home.nest.com/) as well.