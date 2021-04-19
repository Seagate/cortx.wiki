Here are instructions on how to setup your CORTX server in Cloudshare for the hackathon.

The Cloudshare environment gives you access to a CORTX instance running on a remote server with S3 credentials already preconfigured.

In this walkthrough we will show you

*   [**How to Setup your CORTX instance**](https://github.com/Seagate/cortx/wiki/CORTX-Cloudshare-Setup-for-April-Hackathon-2021#how-to-setup-your-cortx-instance)
*   [**How to read and write data to your CORTX instance**](https://github.com/Seagate/cortx/wiki/CORTX-Cloudshare-Setup-for-April-Hackathon-2021#how-to-read-and-write-data-to-your-cortx-instance)
*   [**How to Create new S3 accounts**](https://github.com/Seagate/cortx/wiki/CORTX-Cloudshare-Setup-for-April-Hackathon-2021#how-to-add-new-s3-accounts)

# How to Setup your CORTX instance.

**Pre-requisites:** 
Before you start you should have received an e-mail like the one below. 
If you have not let us know in slack and we will send you an invitation.

![](https://user-images.githubusercontent.com/950172/115115878-9e2c5080-9f4b-11eb-9f5b-ee67c73c9a9c.png)

***

### Step 1:  Click the link in the e-mail to “access your self-paced class” 
### Step 2:  Once you log in you should see your three Virtual Machines booting up, as can be seen by the spinning circles in the top tabs. 
* _**Wait a couple of minutes for all the machines to be 100% before proceeding on.**_ 
* You should see 3 machines.
 (1) cortx-va-1.0.3
 (2) Ubuntu 20.04 LTS Server Singleton
 (3) Windows Server 2019 Standard
 \[JB: please provide the names of the three to reassure the reader that they are looking at the right thing\]._
### Step 3:  Select the cortx-va-1.03 machine

Once logged in you should see a screen like the one below:

![](https://user-images.githubusercontent.com/950172/114911434-da3ca580-9dd3-11eb-8660-6f1ea5e74fe1.png)

_**Hint: To copy and paste use the virtual keyboard on the left-hand menu**_

![](https://user-images.githubusercontent.com/950172/114910942-55ea2280-9dd3-11eb-8651-6be42d5ed556.png)

4\. Add route to gateway: `sudo route add default gw 192.168.2.1 ens33` \[JB: by pasting this into the CORTX VM\]

# Create an S3 account and Write Data to your CORTX instance

# How to Read and Write data to your CORTX instance

*   Get your Server URL (CORTX endpoint) from the **Connection Details section -> External address** on your cortx-va-1.03 VM

![](https://user-images.githubusercontent.com/950172/114912849-571c4f00-9dd5-11eb-9795-c65b21f6a0d1.png)

*   Check that you can connect to the CORTX server by pinging it from a computer outside the cloudshare environment by pinging the address (if you run into issues let us know on slack)

![](https://user-images.githubusercontent.com/950172/114912880-63081100-9dd5-11eb-84c5-e1f60dc702a1.png)

**Checking that you can connect to the CORTX server and read and write data**

*   You can use an S3 client like [Cyberduck](https://cyberduck.io/) to test connection to the server to do this you will need the **Server URL, Access Key and Secret Key.**

In Cyberduck -> Open connection 

Select **Amazon S3** as the connection type and add the Server URL, Access Key ID and Secret Access Key 

*   Server URL: the same one you just pinged in the previous instruction
*   Access Key: `AKIAtEpiGWUcQIelPRlD1Pi6xQ`
*   Secret Key: `YNV6xS8lXnCTGSy1x2vGkmGnmdJbZSapNXaSaRhK`

**Note:** Make sure to use the secret key on this page (shown right above here) and not the one from the notepad on the windows server (i.e. the .csv file).

![](https://user-images.githubusercontent.com/950172/115065656-3fab9780-9ea3-11eb-8441-e363f7081c14.png)

\[jb: then click Connect?  Then what?\]  I clicked connect and got an error:

![](https://user-images.githubusercontent.com/2047294/115097507-e580f580-9ee7-11eb-8d4c-632bd4f7c160.png)

Once you have connected you will be able to upload data to your s3 bucket. 

# **How to Add new S3 accounts** 

Open the Windows Server 2019 Standard Machine in cloudshare. 

Open Chrome and go to `http://192.168.2.102:28100/#/manage` \[jb: for me it was already open and at this URL\] \[Patrick: for me it was already open and at this URL, but when I entered `http://192.168.2.102:28100` into Chrome I got an error in Chrome that the IP didn't return any data, so I entered `http://192.168.2.102:28100/#/manage` into Chrome and this worked fine with no issue\]

Username: `admin`  

Password: `Admin_123` 

**To create new S3 accounts:**  

In the CORTX management console you can create new S3 accounts by going to “Manage” -> Add new account \[jb: why do I want to add a new account?  Do I create a new admin account?  A new S3 account?\]

![](https://user-images.githubusercontent.com/950172/115048668-a5415900-9e8e-11eb-8eb2-64497776cc94.png)

\[jb: and then what?\]