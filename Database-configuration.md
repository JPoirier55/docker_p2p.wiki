# Database config

Setup master and file nodes (from readme)
```
docker run -d -e PORT_NUM=8001 -e TCP_PORT_NUM2=65501 -e TCP_PORT_NUM=65001 -p 8001:8001 <docker image ID>
docker run -d -e PORT_NUM=8002 -e TCP_PORT_NUM2=65502 -e TCP_PORT_NUM=65002 -p 8002:8002 <docker image ID>
docker run -d -e PORT_NUM=8003 -e TCP_PORT_NUM2=65503 -e TCP_PORT_NUM=65003 -p 8003:8003 <docker image ID>
```

In our case, the master is the first command, so is port 8001 for the webserver.

Go to http://127.0.0.1:8001/admin and login with user 'admin' and password 'pw'

Assuming there are no other docker containers on the system, docker will assign the ip addresses to the nodes in order.
This means that master will be 172.17.0.2, and file node port 8002 will be 172.17.0.3, and file node port 8003 will be 172.17.0.4.

Create a filenode with the 2 ip addresses of the file nodes, with ports that are the same as TCP_PORT_NUM for that node.

EX. with nodes from above
- node1: 172.17.0.3, port1: 65002
- node2: 172.17.0.4, port2: 65003

When you upload a file to the master node, this will direct the socket to send the first half of the file to node1, and the second half to node2, on the corresponding ports. Each file is split then renamed with a prefix of first_ or second_ depending on the first or second half. 

Downloading the file from another master node is as simple as creating an entirely separate cluster with one master and two file nodes, and searching from this new master to the other, for the specified file. The entirety of the TCP connections and splitting is behind the scenes.
