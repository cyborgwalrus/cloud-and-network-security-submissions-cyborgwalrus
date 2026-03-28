# Cloud and Network Security Lab 1: Network Security

## Task 1: Setup Installation

![alt text](image.png)

I set up the Virtual machines and terraform on a WSL kali instance, which made things a bit more complicated. My installed version of terraform didn't support `data "template_file" "user_data"...` syntax, and had to be replaced with 
```
locals {
    user_data      = templatefile("${path.module}/config/cloud_init.yml", {})
    network_config = templatefile("${path.module}/config/network_config.yml", {})
 }

...
    user_data      = local.user_data
    network_config = local.network_config
```

## Task 2: Run the Virtual Network

### Terraform init, plan and apply

After doing the setup steps from Task 1, I initialized terraform with `terraform init`:
![alt text](image-2.png)

`terraform plan` planned to add 12 resources:
![alt text](image-1.png) 

The virtual network started successfully with `terraform apply`:
![alt text](image-3.png)

### Virt-manager

`virt-manager` shows 3 running virtual machines:
![alt text](image-4.png)

### LAN setup

After following the specification for the LAN network, the Kali VM was given the IP address `10.0.0.12` and is routed to the gateway IP `10.0.0.1` which is the one that was given to the Pfsense VM LAN interface:
![alt text](image-7.png)

I was able to access the PfSense web interface at `https://10.0.0.1` from the Kali VM and complete the setup Wizard:
![alt text](image-8.png)

While I was exploring the PfSense CLI interface, I accidentally configured the WAN interface, allowing the Kali VM to access the internet. I was able to disable it from the web interface.

### LAN ping test

I started a ping from the Ubuntu VM to the Kali VM, but the traffic wasn't visible in the PfSense packet capture (no traffic between 10.0.0.12 and 10.0.0.13):
![alt text](image-9.png)

Based on a traceroute showing only one hop from Kali to Ubuntu, it looks like the ping traffic is being routed directly between the VMs using the virtual adapter, bypassing the PfSense firewall:
![alt text](image-10.png)

## Task 3: Host Discovery

### Nmap scan inside the LAN network

Running an nmap scan from the Kali VM using the command `nmap 10.0.0.0/24` shows 3 hosts on the network:

- PfSense VM at 10.0.0.1
- Kali VM at 10.0.0.12
- Ubuntu VM at 10.0.0.13

![alt text](image-11.png)

### Nmap scan from the host machine

Running `nmap 10.0.0.0/24` from the Kali WSL hosting the virtual machines can't find the hosts on the LAN network, which is expected after the WAN interface was disabled:
![alt text](image-13.png)

### Extracting more host info using nmap

Running `sudo nmap 10.0.0.0/24 -PE -PM -PP` from the Kali VM gives us the MAC addresses of the hosts on the LAN network (except the Kali VM itself):
![alt text](image-14.png)

### Accessing the HTTP service from Kali VM

The HTTP nginx service running on the Ubuntu VM is accessible from the Kali VM at `http://10.0.0.13`:
![alt text](image-12.png)

## Task 4: File transfer through ICMP Tunneling

### Send hackers_data.txt file as ICMP packets to kali linux

I started a wireguard capture on the Kali VM (10.0.0.12) and sent the file using from the Ubuntu VM using `hping3`:
`sudo hping3 -1 10.0.0.12 --data 3919 --file hackers_data.txt --count 1` (The data size is the file size in bytes)

The file was successfully sent as ICMP packets and captured in the Kali VM's wireshark. It arrived in multiple packets with data field size of 1480 bytes:
![alt text](image-15.png)

### Pull out (data.data) field from the .pcap file using tshark

I combined the packet's data fields into a hex file using the following tshark command:
`tshark -r icmp_smuggling.pcap -Y "icmp" -T fields -e data.data > payload_hex.txt`

![alt text](image-16.png)