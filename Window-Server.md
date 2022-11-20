# home

* [Installing Window Server](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022)
* [Setup Window Server](#Setup-Window-Server)
* [Setup IP Address](#Setup-IP-Address)
* [Security Identifiers (SIDs)](#Security-Identifiers)

### Setup-Window-Server
- Install Window Server
 
![image](https://user-images.githubusercontent.com/55839355/202822821-c96b517d-ef63-4ff1-aa58-fa844792aa24.png)

- Create partitions for the difference purpose like file server and user data server
![image](https://user-images.githubusercontent.com/55839355/202822681-e8ebba38-e325-455f-9c87-2b1d77e103d1.png)

- For the production server it is recommended to give space like 100GByte and above for the partition
![image](https://user-images.githubusercontent.com/55839355/202823057-c25d8aa3-d8e7-4445-a692-cf148c1efd04.png)
- Setup your administrator account
![image](https://user-images.githubusercontent.com/55839355/202823220-926fcfe7-f3ec-48be-9001-73223c7675fa.png)

![image](https://user-images.githubusercontent.com/55839355/202845481-912c1968-021a-4240-84d5-7b6ac90bbb27.png)

[home](#home)

### Setup-IP-Address
- type `sconfig` from your pc
- set the `window update setting` to manual
![image](https://user-images.githubusercontent.com/55839355/202845797-4ecba8f0-d2b0-4f09-86d4-006e394c2689.png)
- Next give the server a static IP address
![image](https://user-images.githubusercontent.com/55839355/202845835-15a1c546-1bff-46cd-a053-500ff65b2026.png)
![image](https://user-images.githubusercontent.com/55839355/202845921-189fc6d0-bb81-430b-b269-12c766922315.png)
- Rename your server computer name
- Run the window Update to make sure it is free of bug in the future running your server<br>
![image](https://user-images.githubusercontent.com/55839355/202846096-ec3f653e-056a-40af-8c64-2d9358d564c3.png)

[home](#home)

### Security-Identifiers
- Every time we create a new user for the server the server will auto assign a security identifiers SID for the user<br>
![image](https://user-images.githubusercontent.com/55839355/202846304-3442f31b-f3aa-4cd8-bcf9-bfe8050a7728.png)

![image](https://user-images.githubusercontent.com/55839355/202846457-ce6c5a6a-3688-4d4a-acf8-ad39300c3ed0.png)
- Get the User `objectSid` at windows PowerShell <br>
  PS C:\Users\Administrator> Get-ADUser -Identity Lim -Properties -
