# **1: Mongodb Website Setup**

Go to [mongodb](https://www.mongodb.com/) and select `Create`, follow the instruction until you are back at the dashboard.

![Dashboard.](https://raw.githubusercontent.com/Pilot1782/bad_copenheimer/doc-resources/Screenshot%202022-12-16%2012.13.53%20PM.png)

----
# **2: Connect to the cluster**

Then select `Connect`>`MongoDB Drivers`>`Driver` (select python)>`Version` (select the correct version)>Copy the text provided and replace `<password>` with your password.

![Copy text in highlighted area](https://raw.githubusercontent.com/Pilot1782/bad_copenheimer/doc-resources/Screenshot%202022-12-16%2012.18.18%20PM.png)


----
# **3: Paste The Link**

Paste the new link into ```MONGO_URL = "LINK GOES HERE"``` in privVars.py

----
# **4: Network Access**

In the database deployments page, on the left menu select `Network Access`:

![Select the button on the left](https://raw.githubusercontent.com/Pilot1782/bad_copenheimer/doc-resources/Screenshot%202023-05-06%20131827.png)

Then select `ADD IP ADDRESS` and enter your WAN ip address.