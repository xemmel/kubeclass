## Raw frames


#### Get MAC address 

```bash
multipass exec server2 -- ip -br link


```
#### Set promics 

##### on

```bash
multipass exec server3 -- sudo ip link set eth0 promisc on

```


##### off

```bash
multipass exec server3 -- sudo ip link set eth0 promisc off

```



#### Listen


```bash
multipass exec server2 -- sudo tcpdump -i eth0 -nn -e 'ether proto 0x88b5'

```




#### Send 

```bash

multipass exec server1 -- sudo python3 -c '
import socket

s = socket.socket(socket.AF_PACKET, socket.SOCK_RAW)
s.bind(("eth0", 0))

mac = input("MAC address (leave blank for broadcast): ").strip()
mac = mac.replace(":", "") or "ffffffffffff"
message = input("Message: ")

destination = bytes.fromhex(mac)
with open("/sys/class/net/eth0/address") as f:
    source = bytes.fromhex(f.read().strip().replace(":", ""))
ethertype = bytes.fromhex("88b5")
payload = message.encode("utf-8").ljust(46, b"\x00")

frame = destination + source + ethertype + payload

s.send(frame)
'


```


## ARP (Address Resolution Protocol)

### View Network interfaces

```bash
ip -br link

```

### View ARP's (IPv4)

```bash
ip -4 neighbour show

```

### Remove an entry in ARP table

```bash
sudo ip -4 neighbour del 10.193.226.96 dev mpqemubrzone1

```



## Network namespaces

### List

```bash
ip netns list

```

### Create

```bash
sudo ip netns add lab1

```

### Delete

```bash
sudo ip netns delete lab1

```