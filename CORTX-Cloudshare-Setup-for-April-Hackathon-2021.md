Here are instructions on how to setup your CORTX server in Cloudshare for the hackathon.

In this walkthrough we will show you

*   [**How to Setup your CORTX instance**](https://github.com/Seagate/cortx/wiki/CORTX-Cloudshare-Setup-for-April-Hackathon-2021#how-to-setup-your-cortx-instance)
*   [**How to read and write data to your CORTX instance**](https://github.com/Seagate/cortx/wiki/CORTX-Cloudshare-Setup-for-April-Hackathon-2021#how-to-read-and-write-data-to-your-cortx-instance)
*   [**How to Create new S3 accounts**](https://github.com/Seagate/cortx/wiki/CORTX-Cloudshare-Setup-for-April-Hackathon-2021#how-to-add-new-s3-accounts)

# How to Setup your CORTX instance.

1.  Click the link in the e-mail to “access your self-paced class”
2.  Once you log in you should see your Virtual Machines booting up. _**Wait for all the machines to be 100% before proceeding on**._
3.  Select the cortx-va-1.03 machine

Username: `cortx`

Password: `opensource!`

Once logged in you should see a screen like the one below:

![](https://user-images.githubusercontent.com/950172/114911434-da3ca580-9dd3-11eb-8660-6f1ea5e74fe1.png)

_**Hint: To copy and paste use the virtual keyboard on the left-hand menu**_

![](https://user-images.githubusercontent.com/950172/114910942-55ea2280-9dd3-11eb-8651-6be42d5ed556.png)

Set the date to the **current time**: Example  `sudo date -s “4 APR 2021 11:00”`

Add route to gateway: `sudo route add default gw 192.168.2.1 ens33`

# How to Read and Write data to your CORTX instance

Get your Server URL (CORTX endpoint) from the **Connection Details section -> External address** on your cortx-va-1.03 VM 

![](https://user-images.githubusercontent.com/950172/114912849-571c4f00-9dd5-11eb-9795-c65b21f6a0d1.png)

Check that you can connect to the CORTX server by pinging it from a computer outside the cloudshare environment by pinging the address (if you run into issues let us know on slack)

![](https://user-images.githubusercontent.com/950172/114912880-63081100-9dd5-11eb-84c5-e1f60dc702a1.png)

**Checking that you can connect to the CORTX server** 

You can use an S3 client like [Cyberduck](https://cyberduck.io/) to test connection to the server to do this you will need the **Server URL, Access Key and Secret Key.** 

You can use this example (already setup on your server) to  

Server URL: From earlier instructions 

Access Key: `AKIAtEpiGWUcQIelPRlD1Pi6xQ` 

Secret Key: `YNV6xS8lXnCTGSy1x2vGkmGnmdJbZSapNXaSaRhK` 

For example, in Cyberduck -> Open connection 

Select Amazon S3 as the connection type and add the Server URL, Access Key ID and Secret Access Key 

![](https://user-images.githubusercontent.com/950172/114912884-63081100-9dd5-11eb-87f0-49dea44ffb93.png)

# **How to Add new S3 accounts** 

Open the Windows Server 2019 Standard Machine in cloudshare. 

Open Chrome and go to `http://192.168.2.102:28100` 

Username: `admin`  

Password: `Admin_123` 

**To create new S3 accounts:**  

In the CORTX management console you can create new S3 accounts by going to “Manage” -> Add new account 

![](https://user-images.githubusercontent.com/950172/114912883-63081100-9dd5-11eb-892b-90894054df5f.png)

![](https://user-images.githubusercontent.com/950172/114912881-63081100-9dd5-11eb-80a9-bac09a28f382.png)

![](https://user-images.githubusercontent.com/950172/114912885-63081100-9dd5-11eb-8fe3-14f17e7c45ca.png)