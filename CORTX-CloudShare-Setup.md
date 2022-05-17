Here are instructions on how to setup your CORTX server in CloudShare for the hackathon.

The CloudShare environment gives you access to a CORTX instance running on a remote server with S3 credentials already preconfigured.

In this walkthrough we will show you

*   How to setup your CORTX instance
*   How to read and write data to your CORTX instance
*   How to manage your CORTX instance and create and manage S3 accounts

# How to Setup your CORTX instance.

**Pre-requisites:**  
Before you start you should have received an e-mail from 'donotreply@cloudshare.com' like the one below which should have a subject line like 'Patrick Hession of Seagate has invited you to try the "CORTX RGW OVA Hackathon"'.  If you have not received an email like this, please let us know in slack and we will send you an invitation.


![first](https://user-images.githubusercontent.com/23244853/168901928-51a1a502-a0da-4ade-9bdc-5b8b6071c27a.PNG)

---

### Step 1: 
Click the link in the e-mail to “access your self-paced class”

### Step 2: 
Once you log in you should see your Virtual Machines booting up, as can be seen by the spinning circle in the top tab.

_**Wait a couple of minutes for all the machines to be 100% before proceeding on.**_

You should see a terminal like shown in this screenshot:

![third](https://user-images.githubusercontent.com/23244853/168902414-bb9f93c9-2f6d-4e16-b20d-5ed390d95da3.PNG)

### Step 3: 
Make sure you are root user `sudo su -`

# How to Read and Write data to your CORTX instance

Fantastic, now your CORTX instance is ready for action!  The next step is to test it by reading and writing some data to it.

**Steps:**

*   Get your Server URL (CORTX endpoint) from the **Connection Details section -> External address** on your cortx-va-1.03 VM

![](https://user-images.githubusercontent.com/950172/114912849-571c4f00-9dd5-11eb-9795-c65b21f6a0d1.png)

*   Check that you can connect to the CORTX server by pinging it from a computer **outside** the CloudShare environment by using the address above (if you run into issues let us know on slack)

![](https://user-images.githubusercontent.com/950172/114912880-63081100-9dd5-11eb-84c5-e1f60dc702a1.png)

**Check that you can connect to the CORTX server and read and write data**

*   You can use an S3 client like [Cyberduck](https://cyberduck.io/) to test the connection to the server. To do this you will need the **Server URL, Access Key and Secret Key.**
*   Cyberduck (or whatever S3 client you choose) can either run from within CloudShare on the Windows VM or, since the S3 interface is public, you can run Cyberduck from any system that you would like (such as your personal laptop, etc).

In Cyberduck -> Open connection 

First, select **Amazon S3** as the connection type and then add the Server URL, Access Key ID and Secret Access Key 

*   Server URL: the same one you just pinged in the previous instruction
*   Access Key: `AKIAtEpiGWUcQIelPRlD1Pi6xQ`
*   Secret Key: `YNV6xS8lXnCTGSy1x2vGkmGnmdJbZSapNXaSaRhK`

![](https://user-images.githubusercontent.com/950172/115065656-3fab9780-9ea3-11eb-8441-e363f7081c14.png)

Once you connect you should see an existing bucket `testbucket` where you can read and write data to.

![](https://user-images.githubusercontent.com/950172/115274196-46c9e400-a0f5-11eb-9e67-c0e3507099d7.png)

To test writes, simply drag and drop files into the testbucket.  Reads are done by dragging files from the testbucket.  You can verify that your IO is working by going to the Windows VM and looking for activity in the CORTX dashboard which is described in the next section.  You may see a warning about a certification error which is expected since this VM is running in a test environment.  Please just select to ignore the warning by clicking on Continue:

![](https://user-images.githubusercontent.com/2047294/115280038-af6c8d00-a104-11eb-89c5-0963804ce93d.png)

# **How to Access the Management Interface** 

You can access the management interface by using the Windows Server 2019 machine in CloudShare.  

Open the Windows Server 2019 Standard Machine in CloudShare. 

If not already open, open Chrome and go to `http://192.168.2.102:28100/#/manage` 

Username: `admin`  

Password: `Admin_123` 

Once here, you can see the network activity which is a good way to verify that your reads and writes are working correctly:

![](https://user-images.githubusercontent.com/2047294/115280310-070af880-a105-11eb-80bb-86d3261d11ff.png)

The next thing you might want to do is create new S3 accounts.  Most integrations probably will not need to do this but, if you need or want multiple S3 accounts, please use the following instructions.

**To create new S3 accounts:**  

In the CORTX management console, you can create new S3 accounts by going to “Manage” -> S3 account -> Add new account 

![](https://user-images.githubusercontent.com/950172/115275445-a674bf00-a0f6-11eb-9746-ab48ffb49464.png)

When you create a new S3 account, there will be a popup window showing the Access Key and the Secret Key both of which you will need to copy.  You can then use these new credentials to create new buckets and store and retrieve objects in them.

Happy hackathoning!  Please reach out to us in Slack if you have any questions with any of this.