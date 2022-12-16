**1: Mongodb Website Setup**

Go to [mongodb](https://www.mongodb.com/) and select `Create`, follow the instruction until you are back at the dashboard.

![Dashboard.](https://raw.githubusercontent.com/Pilot1782/bad_copenheimer/doc-resources/Screenshot%202022-12-16%2012.13.53%20PM.png)

----
**2: Connect to the cluster**

Then select `Connect`>`MongoDB Drivers`>`Driver` (select python)>`Version` (select the correct version)>Copy the text provided and replace `<password>` with your password.

![Copy text in highlighted area](https://raw.githubusercontent.com/Pilot1782/bad_copenheimer/doc-resources/Screenshot%202022-12-16%2012.18.18%20PM.png)


----
**2: Setup the bot**

Paste the new link into ```    MONGO_URL = "mongodb+srv://..."``` in line 16, and make sure the token is replaced as well.