Here are instructions on how to setup your CORTX server in Cloudshare for the hackathon.

In this walkthrough we will show you

*   [**How to Setup your CORTX instance**](https://github.com/Seagate/cortx/wiki/CORTX-Cloudshare-Setup-for-April-Hackathon-2021#how-to-setup-your-cortx-instance)
*   [**How to read and write data to your CORTX instance**](https://github.com/Seagate/cortx/wiki/CORTX-Cloudshare-Setup-for-April-Hackathon-2021#how-to-read-and-write-data-to-your-cortx-instance)
*   **How to Create new S3 accounts.**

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