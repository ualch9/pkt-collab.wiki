There are multiple ways of establishing a multiuser connections in Packet Tracer. 
This document outlines my preferred method of multiuser connections over WAN, using ZeroTier to establish a Peer to Peer VPN (P2PVPN).

TL;DR: Simulate a LAN environment using ZeroTier as a P2P VPN then connect Packet Tracer clients using the Multiuser topology device.

# The goods
## 1. Download the ZeroTier client
https://www.zerotier.com/download/

## 2. Create a ZeroTier Central account (optional, read below)
You only need 1 ZeroTier Central account per network. 
- If you are **creating** a network, you will need an account. Visit https://my.zerotier.com/login.
- If you are **joining** a network, you do not need an account.

## 3. Create a network in ZeroTier Central (skip if you are joining a network)
a. Upon logging in, go to <kbd>Networks</kbd> → <kbd>Create a Network</kbd>.
![Screen Shot 2020-03-19 at 10 47 37 PM](https://user-images.githubusercontent.com/22162410/77140408-becb6380-6a36-11ea-9f2f-8904c1361a1a.png)

b. A new network will appear with a unique ID and a random name. Select it and change the name to something that you can identify. 
![Screen Shot 2020-03-19 at 10 47 43 PM](https://user-images.githubusercontent.com/22162410/77140431-d0147000-6a36-11ea-8ab2-62796fa70659.png)

c. Go to <kbd>Advanced</kbd> → <kbd>IPv4 Auto-Assign</kbd>. Choose a network that is least likely to collide with your own network. In general, maybe avoid `192.168.0.0/16` networks.
![Screen Shot 2020-03-19 at 10 48 01 PM](https://user-images.githubusercontent.com/22162410/77140451-dc98c880-6a36-11ea-9f75-e516d0d207b0.png)

d. Scroll down to <kbd>Members</kbd>. This is your network ID. You will use this to connect your computer to the ZeroTier network.
![Screen Shot 2020-03-19 at 10 48 09 PM](https://user-images.githubusercontent.com/22162410/77140668-8710eb80-6a37-11ea-9f9a-65a36e13fd3b.png)

d. Go to <kbd>Members</kbd> → <kbd>Preview a beta Members interface</kbd>

## 4. Join the network
### Linux
idunno probably the same as macos

### macOS
In Terminal:
```zsh
sudo zerotier-cli join af415e486f723c73
```

### Windows
Open ZeroTier One from the Taskbar. Select <kbd>Join Network...</kbd>.
![zerotier_open_from_taskbar](https://user-images.githubusercontent.com/22162410/77140297-685e2500-6a36-11ea-94d9-ed8d0f37a63a.png)

Type in the network ID from the previous step.
![Screen Shot 2020-03-19 at 10 57 52 PM](https://user-images.githubusercontent.com/22162410/77140503-14077500-6a37-11ea-8290-5563e8ac38c7.png)