**1: Mongodb Website Setup**

Go to [mongodb](https://www.mongodb.com/) and select `Create`, follow the instruction until you are back at the dashboard.

Then select `Connect`>`MongoDB Drivers`>`Driver` (select python)>`Version` (select the correct version)>Copy the text provided and replace `<password>` with your password.

Paste the new link into ```    MONGO_URL = "mongodb+srv://..."``` in line 16, and make sure the token is replaced as well.