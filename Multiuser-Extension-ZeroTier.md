This document explains setting up multiuser connections using ZeroTier to establish a Peer-to-Peer VPN. This method will not work on your district computer.

If you've ever set up Hamachi to play games with your friends, like a Minecraft server running on your computer, ZeroTier works similarly. ZeroTier is an open-source peer-to-peer VPN, as opposed to Hamachi's proprietary hosted VPN.

TLDR: Use ZeroTier as a VPN then connect Packet Tracer clients using the Multiuser topology device. Related CCNA Lab: `10.4.1.2 Packet Tracer Multiuser`.

# Contents
 - [Setting up ZeroTier](#setting-up-zerotier)
 - [Setting up Packet Tracer](#setting-up-packet-tracer)

# Setting up ZeroTier
## 1. Download the ZeroTier client
https://www.zerotier.com/download/

## 2. Create a ZeroTier Central account (optional, read below)
You only need one ZeroTier Central account per network.
- If you are **creating** a network, you will need an account. Visit https://my.zerotier.com/login.
- If you are **joining** a network, you do not need an account. Skip to [step 4](#4-join-the-network).

## 3. Create a network in ZeroTier Central (skip if you are joining a network)
a. Upon logging in, go to <kbd>Networks</kbd> → <kbd>Create a Network</kbd>.
![Screen Shot 2020-03-19 at 10 47 37 PM](https://user-images.githubusercontent.com/22162410/77140408-becb6380-6a36-11ea-9f2f-8904c1361a1a.png)

b. A new network will appear with a unique ID and a random name. Select it and change the name to something that you can identify. 
![Screen Shot 2020-03-19 at 10 47 43 PM](https://user-images.githubusercontent.com/22162410/77140431-d0147000-6a36-11ea-8ab2-62796fa70659.png)

c. Go to <kbd>Advanced</kbd> → <kbd>IPv4 Auto-Assign</kbd>. Choose a network that is least likely to collide with your own network. In general, maybe avoid `192.168.0.0/16` networks.
![Screen Shot 2020-03-19 at 10 48 01 PM](https://user-images.githubusercontent.com/22162410/77140451-dc98c880-6a36-11ea-9f75-e516d0d207b0.png)

d. Scroll down to <kbd>Members</kbd>. This is your network ID. You will use this to connect your computer to the ZeroTier network.
![Screen Shot 2020-03-19 at 10 48 09 PM](https://user-images.githubusercontent.com/22162410/77140668-8710eb80-6a37-11ea-9f9a-65a36e13fd3b.png)

## 4. Join the network
### macOS & Linux
In Terminal:
```bash
sudo zerotier-cli join NETWORK_ID
```

Example:
```bash
alanchu@Alans-mBP ~ % sudo zerotier-cli join af415e486f723c73
200 join OK
```
The `200` indicates HTTP Status Code OK.

### Windows
| | |
| ------------- |-------------|
| 1. Open ZeroTier One from the Taskbar. Select <kbd>Join Network...</kbd>. | ![zerotier_open_from_taskbar](https://user-images.githubusercontent.com/22162410/77187948-7e99ce80-6a92-11ea-92f8-e6a990aa3f3f.png)|
| 2. Type in the network ID from the previous step. | ![Screen Shot 2020-03-19 at 10 57 52 PM](https://user-images.githubusercontent.com/22162410/77188108-bb65c580-6a92-11ea-95cd-306a3aab9926.png)|
| 3. The network now appears in the menu, make sure it is selected. | ![Screen Shot 2020-03-19 at 10 58 04 PM](https://user-images.githubusercontent.com/22162410/77189142-57dc9780-6a94-11ea-85c9-3c746cbee3c2.png)|
| 4. Select <kbd>Show Networks...</kbd>. You will notice that you have added the network, but the status says `ACCESS_DENIED`. | ![Screen Shot 2020-03-19 at 10 58 07 PM](https://user-images.githubusercontent.com/22162410/77189589-0aacf580-6a95-11ea-940d-c006aa5bf766.png) |

## 5. Approving connections
For security, you will have to manually approve each new connection to your network. You may turn this off and automatically accept all new connections, but that is not recommended.

To start, go to <kbd>Members</kbd> → <kbd>Preview a beta Members interface</kbd>
| | |
| ------------- |-------------|
| When you connect a device, that device shows up as RED in the control panel. | ![Screen Shot 2020-03-19 at 10 49 00 PM](https://user-images.githubusercontent.com/22162410/77190157-fd443b00-6a95-11ea-8a3c-5245769fe1d2.png)|
| To approve the connection, check the checkmark at the top-right corner of the device card. After a couple of seconds, the connection will establish and the card will turn GREEN. | ![Screen Shot 2020-03-19 at 10 49 13 PM](https://user-images.githubusercontent.com/22162410/77190192-0cc38400-6a96-11ea-8496-d6043723f429.png) |

| When you have added two connections successfully, this is how the control panel should look like. |
| :-- |
| ![Screen Shot 2020-03-20 at 12 10 36 PM](https://user-images.githubusercontent.com/22162410/77198415-29ff4f00-6aa4-11ea-8517-7d08f4859819.png) |



## 6. Testing your connection (ping!)

| | |
| ------------- | ------------- |
| You will notice that ZeroTier acts as a NIC in your computer. | ![][control-panel-nic-screenshot] |
| So, if you `ipconfig`, you can find the IPv4 address associated with your computer on the ZeroTier network |  ![][ipconfig-screenshot] |
| Grab your partner's IP address and try to ping it. | ![][ping-screenshot] | 

[control-panel-nic-screenshot]: https://user-images.githubusercontent.com/22162410/77191161-c2430700-6a97-11ea-92d7-d80d47b78317.png
[ipconfig-screenshot]: https://user-images.githubusercontent.com/22162410/77191148-bf481680-6a97-11ea-8a66-21edbd57fd2b.png
[ping-screenshot]: https://user-images.githubusercontent.com/22162410/77191143-be16e980-6a97-11ea-8c26-70a7cf15e319.png

# Setting up Packet Tracer
| | |
| --- | --- |
| 1. Go to <kbd>Extensions</kbd> -> <kbd>Multiuser</kbd> -> <kbd>Listen</kbd>. Here you can see that our ZeroTier IP is in this list. The default password is lowercase `cisco`. | ![](https://user-images.githubusercontent.com/22162410/77216279-73689200-6ad6-11ea-84f8-fcfbbf849efd.png) |
| 2. On your partner's computer, click the Multiuser Connection icon (represented as a cloud with three lines). Then click the Remote Network icon and add a Remote Network to the topology. Click on the Multiuser Connection icon you just added. Change the Connection Type to `Outgoing` and enter the IP address of your computer.  | ![](https://user-images.githubusercontent.com/22162410/77216281-75325580-6ad6-11ea-9711-9dba7d0816a2.png) |
| 3. On your computer, you will get an alert that your partner is trying to connect. Accept the connection. | ![](https://user-images.githubusercontent.com/22162410/77216282-75325580-6ad6-11ea-98ae-6025ae4fddd2.png) |
| 4. You have successfully created a link between your computer and your partner's computer. | ![](https://user-images.githubusercontent.com/22162410/77216341-d8bc8300-6ad6-11ea-913e-6ebe252c871d.png) |
| 5. You can now attach devices to the link and your topology and your partner's topology will act as if it is one topology. | ![](https://user-images.githubusercontent.com/22162410/77216362-f8ec4200-6ad6-11ea-9288-0b65601fddad.png) |