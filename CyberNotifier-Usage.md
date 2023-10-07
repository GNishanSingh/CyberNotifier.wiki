# CyberNotifier
In rapid growing internet, it's very difficult to track the news and article posted over the internet. There are millions of sites and checking those everyday is tough. For solving this issue, i have build the application which help you solve this problem. This application provide interface where you can configuration RSS feed of blogs and cybernotifier will provide the notification on you machine on frequently basis with new articles posted by configured sources.  
## Installation
Follow the below instruction for installation
1. Download zip file from this project release.
2. Extract it on safe place on you machine.
3. After extract, please check if those files are blocked please unblock them.
4. Now, open PowerShell as administrator.
5. Change the directory to extracted folder.
6. Now run following command:
```PowerShell
.\Install-CyberNotifier.ps1
```
### Add Feeds
For adding blog feeds in cybernotifier. Please follow the below steps:
1. Run the CyberNotifier.exe from extracted folder.
2. Now you will see below UI. This UI will help you to manage the blog feeds.  
![CyberNotifier_1](https://github.com/GNishanSingh/CyberNotifier/assets/97340921/f785e304-328a-4421-9348-debbe9895f81)
3. For adding the feeds, please check on Add button. And you will see the below UI for adding feeds.  
![image](https://github.com/GNishanSingh/CyberNotifier/assets/97340921/facaf53c-2e65-4c95-9431-cc140e123db3)
4. Now provide the blog feeds details as shown below:  
![image](https://github.com/GNishanSingh/CyberNotifier/assets/97340921/aefd39a9-c808-4982-b031-acbeca62832c)
 > - **Name** = You can provide any name of your choice. This is only for your reference.
 > - **URL**  = Here, we need to provide RSS Feed url. You can find that easy on blog sites, look for 
![image](https://github.com/GNishanSingh/CyberNotifier/assets/97340921/b5f0ae20-2135-4dd5-b1a8-953cef6d363a) and click on it. It will provide you RSS url.
5. After providing details, click on save. Now this add the feeds in your monitoring list and on new article published by source. It will provide toast notification.
### Delete Feeds
For removing feeds from list, please select the feed and click on delete button.  
![image](https://github.com/GNishanSingh/CyberNotifier/assets/97340921/28d1ec10-0395-41e5-bdc7-937b2f9c0400)
### Modify Feeds
For modification on name or link, please select the feed and click on edit button.  
![image](https://github.com/GNishanSingh/CyberNotifier/assets/97340921/3dfd2ae6-14ca-4764-9f60-d7c19759146b)
## Uninstallation
For uninstalling Cybernotifier service, run the following command
```PowerShell
.\Uninstall-CyberNotifier.ps1
```



