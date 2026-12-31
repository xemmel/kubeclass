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

### Setup full isolated network

```bash
sudo ip netns add lab1
sudo ip netns add lab2

sudo ip link add veth1 type veth peer name veth2

sudo ip link set veth1 netns lab1
sudo ip link set veth2 netns lab2

sudo ip -n lab1 link set veth1 up
sudo ip -n lab2 link set veth2 up

```

#### Disable ipv6

```bash
sudo ip netns exec lab1 sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo ip netns exec lab2 sysctl -w net.ipv6.conf.all.disable_ipv6=1

```

### Verify

```bash
sudo ip -n lab1 -br link
sudo ip -n lab2 -br link

```

#### Verify ipv6

```bash
sudo ip -n lab1 addr show dev veth1
sudo ip -n lab2 addr show dev veth2

```

### Capture frames

#### lab1

```bash
sudo ip netns exec lab1 tcpdump -eni veth1 -XX

```

#### lab2

```bash
sudo ip netns exec lab2 tcpdump -eni veth2 -XX

```

#### Send frames

##### Create Python file

```bash
rm -f sendframe.py
cat <<'EOF' > sendframe.py
import socket

s = socket.socket(socket.AF_PACKET, socket.SOCK_RAW)
s.bind(("veth1", 0))

def ask(prompt, previous):
    value = input(f"{prompt} [{previous}]: ").strip()

    if value.lower() == "exit":
        raise SystemExit(0)

    return value or previous

dst = ""
src = ""
ethertype = "88b5"
payload = "Hello from lab1"

while True:
    dst = ask("Destination MAC", dst)
    src = ask("Source MAC", src)
    ethertype = ask("EtherType", ethertype)
    payload = ask("Payload", payload)

    frame = (
        bytes.fromhex(dst.replace(":", ""))
        + bytes.fromhex(src.replace(":", ""))
        + bytes.fromhex(ethertype)
        + payload.encode()
    )

    print("Frame:", frame.hex(" "))
    print("Bytes sent:", s.send(frame))
    print()
EOF

```

##### Send it

```bash

sudo ip netns exec lab1 python3 sendframe.py

```

### Delete all

```bash
sudo ip netns del lab1
sudo ip netns del lab2

```