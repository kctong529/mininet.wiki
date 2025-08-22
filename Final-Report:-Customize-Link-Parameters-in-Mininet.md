## Background

Mininet already supports setting individual link parameters via its Python API. This makes it straightforward to configure bandwidth, delay, loss, and other properties on a per-link basis. However, the current Mininet CLI has significant limitations in this area.

## Setting Individual Link Parameters in Python

The most reliable way to configure custom link parameters is through Mininet’s Python API using `addLink()` together with `TCLink`.

```python
from mininet.net import Mininet
from mininet.link import TCLink
from mininet.topo import Topo

class CustomTopo(Topo):
    def build(self):
        # Add hosts and switch
        h1 = self.addHost('h1')
        h2 = self.addHost('h2')
        h3 = self.addHost('h3')
        s1 = self.addSwitch('s1')
        
        # Add links with individual parameters
        self.addLink(h1, s1, bw=10, delay='5ms', loss=1)     # 10 Mbps, 5ms delay, 1% loss
        self.addLink(h2, s1, bw=100, delay='1ms', loss=0)    # 100 Mbps, 1ms delay, no loss
        self.addLink(h3, s1, bw=1, delay='50ms', loss=5)     # 1 Mbps, 50ms delay, 5% loss

# Create and start network
topo = CustomTopo()
net = Mininet(topo=topo, link=TCLink)  # TCLink is required for traffic control
net.start()
```

## Key Requirements

When using traffic control parameters, remember:

- You must specify `link=TCLink` when creating the Mininet instance.
- `TCLink` relies on Linux’s **`tc`** utility, enabling bandwidth limits, delay, packet loss, and queue control.
- The same requirement applies to the extended CLI commands described later (`addlink`/`updatelink`).

## Supported Parameters

Each link can be configured with:

- **Bandwidth (`bw`)**: Mbps, e.g. `bw=10`
- **Delay (`delay`)**: propagation delay, e.g. `delay='10ms'`
- **Packet loss (`loss`)**: percentage, e.g. `loss=2`
- **Queue length (`max_queue_size`)**: max packets in buffer
- **Jitter (`jitter`)**: variation in delay (optional, requires `netem`)

## Limitations of the Current CLI

While Mininet supports rich link parameterization via its Python API, the **default CLI does not allow modifying link parameters once the network is running**. This creates two key limitations:

- **Startup only**

  Parameters can be passed at launch with flags such as:

  ```bash
  sudo mn --topo linear,3 --link tc,bw=10,delay=10ms
  ```

  But these apply globally to *all* links, and cannot be fine-tuned per-link.

- **No runtime adjustments**

  Once the topology is up, you cannot change bandwidth, delay, loss, or queue size interactively. Testing scenarios like *“What happens if the delay suddenly increases?”* or *“How does the application react to packet loss?”* require restarting the network.

*This is the gap filled by our extensions*: `addlink` and `updatelink` make link configuration **dynamic**, so you can change conditions on-the-fly and immediately observe the effects (e.g., with `ping`, `iperf`, or live traffic).

## Comparison of Methods

| Method                                 | When applied           | Scope     | Parameters supported                      | Flexibility    |
| -------------------------------------- | ---------------------- | --------- | ----------------------------------------- | -------------- |
| Python API (`addLink` + `TCLink`)      | At topology build time | Per-link  | bw, delay, loss, max\_queue\_size, jitter | Full           |
| Default CLI                            | Startup (global)       | All links | bw, delay, loss                           | Limited        |
| Extended CLI (`addlink`, `updatelink`) | Runtime                | Per-link  | bw, delay, loss, max\_queue\_size | Full (dynamic) |

## Extending the CLI

To address these limitations, we extended the Mininet CLI with two new commands:

- **`addlink`**: Create a new link between two nodes with parameters.
- **`updatelink`**: Modify parameters of an existing link at runtime.

This makes it possible to test link dynamics interactively, without restarting Mininet or writing a new Python topology script.

## Starting the Mininet CLI with a Minimalistic Topology

The example topology `justhost` in our `aalto/three_hosts.py` file creates two hosts (without links) by default for this demonstration.

```bash
$ sudo mn --custom aalto/three_hosts.py --topo justhost --link tc

*** Creating network
*** Adding controller
*** Adding hosts:
h1 h2 
*** Adding switches:

*** Adding links:

*** Configuring hosts
h1 *** defaultIntf: warning: h1 has no interfaces
h2 *** defaultIntf: warning: h2 has no interfaces

*** Starting controller
c0 
*** Starting 0 switches

*** Starting CLI:
```

```bash
mininet> nodes
available nodes are: c0 h1 h2

mininet> links
# No individual link customization possible here

mininet> h1 ping h2
*** defaultIntf: warning: h2 has no interfaces
*** Error: node h2 has no interfaces - cannot resolve IP address
```

## Extended CLI with `addlink`

```bash
mininet> help addlink

Add a link between two nodes with custom parameters.
        Usage: addlink node1 node2 [bw=X] [delay=Xms] [loss=X%]
               [max_queue_size=X]

        Examples:
            addlink h1 s1                    # Basic link with defaults
            addlink h1 s1 bw=10              # 10 Mbps bandwidth
            addlink h1 s1 bw=100 delay=5ms   # 100 Mbps with 5ms delay
            addlink h1 s1 loss=1 bw=50       # 1% loss rate, 50 Mbps

        Parameters:
            bw: bandwidth in Mbps (e.g., bw=10)
            delay: propagation delay (e.g., delay=10ms)
            loss: packet loss percentage (e.g., loss=2)
            max_queue_size: maximum queue size (e.g., max_queue_size=100)

        Note: Requires TCLink to be enabled for traffic control parameters.
```

Example:

```bash
mininet> addlink h1 h2

Added link between h1 and h2
Configured h1 interface with 192.168.12.1/30
Configured h2 interface with 192.168.12.2/30

mininet> iperf h1 h2

*** Iperf: testing TCP bandwidth between h1 and h2 
*** Results: ['124.2 Gbits/sec', '123.8 Gbits/sec']
```

If we try to add a duplicate link:

```bash
mininet> addlink h1 h2 bw=10

Link already exists between h1 and h2
```

## Extended CLI with `removelink`

```bash
mininet> help removelink

Remove a link between two nodes.
        Usage: removelink node1 node2

        Examples:
            removelink h1 s1    # Remove link between h1 and s1
            removelink h2 h3    # Remove link between h2 and h3

        Note: This will remove the first link found between the nodes.
```

Examples:

```bash
mininet> h1 ping h2

PING 192.168.12.2 (192.168.12.2) 56(84) bytes of data.
64 bytes from 192.168.12.2: icmp_seq=1 ttl=64 time=0.310 ms
...

mininet> removelink h1 h2

Removed link between h1 and h2

mininet> h1 ping h2

*** defaultIntf: warning: h2 has no interfaces
*** Error: node h2 has no interfaces - cannot resolve IP address
```

## Extended CLI with `updatelink`

```bash
mininet> help updatelink

Update parameters of an existing link between two nodes.
        Usage: updatelink node1 node2 [bw=X] [delay=Xms] [loss=X%]
               [max_queue_size=X]

        Examples:
            updatelink h1 s1 bw=50           # Change bandwidth to 50 Mbps
            updatelink h1 s1 delay=20ms      # Update delay to 20ms
            updatelink h1 h2 bw=100 loss=1   # Update bandwidth and loss
            updatelink h2 h3 delay=5ms loss=0 # Update delay, remove loss

        Parameters:
            bw: bandwidth in Mbps (e.g., bw=10)
            delay: propagation delay (e.g., delay=10ms)
            loss: packet loss percentage (e.g., loss=2)
            max_queue_size: maximum queue size (e.g., max_queue_size=100)

        Note: Requires TCLink to be enabled for traffic control parameters.
```

Example:

```bash
mininet> updatelink h1 h2 bw=10

(10.00Mbit) (10.00Mbit) Updated link between h1 and h2 with bw=10.0

mininet> iperf h1 h2

*** Iperf: testing TCP bandwidth between h1 and h2 
*** Results: ['9.3 Mbits/sec', '9.3 Mbits/sec']
```

## Testing the Link Parameters

You can now test **bandwidth**, **delay**, **loss**, and **queue size** dynamically.

### Bandwidth

```bash
# Set bandwidth limit
mininet> updatelink h1 h2 bw=20

# Test with iperf to see impact on throughput
mininet> iperf h1 h2
# You should see throughput below 20 Mbits/sec
```

### Delay

```bash
# Add delay to the link
mininet> updatelink h1 h2 delay=50ms

# Test with ping to see round-trip time
mininet> h1 ping -c 5 h2
# You should see RTT around 100ms (50ms each way)
```

Example:

```bash
mininet> updatelink h1 h2 delay=50ms

(50ms delay) (50ms delay) Updated link between h1 and h2 with delay=50ms

mininet> h1 ping -c 5 h2

PING 192.168.12.2 (192.168.12.2) 56(84) bytes of data.
64 bytes from 192.168.12.2: icmp_seq=1 ttl=64 time=105 ms
64 bytes from 192.168.12.2: icmp_seq=2 ttl=64 time=107 ms
64 bytes from 192.168.12.2: icmp_seq=3 ttl=64 time=106 ms
64 bytes from 192.168.12.2: icmp_seq=4 ttl=64 time=105 ms
64 bytes from 192.168.12.2: icmp_seq=5 ttl=64 time=109 ms

--- 192.168.12.2 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4012ms
rtt min/avg/max/mdev = 104.625/106.135/108.767/1.499 ms
```

### Packet Loss

```bash
# Add packet loss
mininet> updatelink h1 h2 loss=5

# Test with ping to see packet loss
mininet> h1 ping -c 20 h2
# You should see roughly 5% packet loss
```

Example:

```bash
mininet> updatelink h1 h2 loss=5

(5.00000% loss) (5.00000% loss) Updated link between h1 and h2 with loss=5.0

mininet> h1 ping -c 20 h2

PING 192.168.12.2 (192.168.12.2) 56(84) bytes of data.
64 bytes from 192.168.12.2: icmp_seq=1 ttl=64 time=0.163 ms
64 bytes from 192.168.12.2: icmp_seq=2 ttl=64 time=0.157 ms
64 bytes from 192.168.12.2: icmp_seq=4 ttl=64 time=0.184 ms
64 bytes from 192.168.12.2: icmp_seq=5 ttl=64 time=0.202 ms
64 bytes from 192.168.12.2: icmp_seq=6 ttl=64 time=0.129 ms
64 bytes from 192.168.12.2: icmp_seq=7 ttl=64 time=0.158 ms
64 bytes from 192.168.12.2: icmp_seq=8 ttl=64 time=0.199 ms
64 bytes from 192.168.12.2: icmp_seq=9 ttl=64 time=0.122 ms
64 bytes from 192.168.12.2: icmp_seq=10 ttl=64 time=0.203 ms
64 bytes from 192.168.12.2: icmp_seq=11 ttl=64 time=0.191 ms
64 bytes from 192.168.12.2: icmp_seq=12 ttl=64 time=0.204 ms
64 bytes from 192.168.12.2: icmp_seq=13 ttl=64 time=0.205 ms
64 bytes from 192.168.12.2: icmp_seq=14 ttl=64 time=0.116 ms
64 bytes from 192.168.12.2: icmp_seq=15 ttl=64 time=0.197 ms
64 bytes from 192.168.12.2: icmp_seq=16 ttl=64 time=0.182 ms
64 bytes from 192.168.12.2: icmp_seq=17 ttl=64 time=0.056 ms
64 bytes from 192.168.12.2: icmp_seq=18 ttl=64 time=0.201 ms
64 bytes from 192.168.12.2: icmp_seq=19 ttl=64 time=0.207 ms
64 bytes from 192.168.12.2: icmp_seq=20 ttl=64 time=0.161 ms

--- 192.168.12.2 ping statistics ---
20 packets transmitted, 19 received, 5% packet loss, time 19460ms
rtt min/avg/max/mdev = 0.056/0.170/0.207/0.039 ms
```

## Queue Size

```bash
# Create a 10 Mbps link with small queue
mininet> updatelink h1 h2 bw=10 max_queue_size=10

# Start iperf server on h2 manually
mininet> h2 iperf -s &

# Generate traffic from h1 to h2 that exceeds 10 Mbps
mininet> h1 iperf -c h2 -P 4 -t 30 &
# -P 4 = 4 parallel connections (creates burst traffic)
# This will try to send much more than 10 Mbps

# Check queue stats on the sending interface
mininet> h1 tc -s qdisc show dev h1-eth0

# Look for output like this:
# qdisc netem 10: root refcnt 2 limit 10 delay 0.0ms
# Sent 12345 bytes 67 pkt (dropped 23, overlimits 0 requeues 0)
#                              ^^^^^^^^^^^
#                              These are queue drops!
```

Example:

```bash
------------------------------------------------------------
Client connecting to 192.168.12.2, TCP port 5001
TCP window size: 85.3 KByte (default)
------------------------------------------------------------
[  2] local 192.168.12.1 port 35494 connected with 192.168.12.2 port 5001
[  4] local 192.168.12.1 port 35500 connected with 192.168.12.2 port 5001
[  1] local 192.168.12.1 port 35488 connected with 192.168.12.2 port 5001
[  3] local 192.168.12.1 port 35510 connected with 192.168.12.2 port 5001
qdisc htb 5: root refcnt 5 r2q 10 default 0x1 direct_packets_stat 0 direct_qlen 1000
 Sent 2096952 bytes 1404 pkt (dropped 27, overlimits 709 requeues 0) 
 backlog 24224b 8p requeues 0
qdisc netem 10: parent 5:1 limit 10
 Sent 2096952 bytes 1404 pkt (dropped 27, overlimits 0 requeues 0) 
 backlog 24224b 8p requeues 0
```

```bash
# Now try with a larger queue
mininet> updatelink h1 h2 bw=10 max_queue_size=1000

# Run the same traffic test
mininet> h1 iperf -c h2 -P 4 -t 30

# Check stats again
mininet> h1 tc -s qdisc show dev h1-eth0
# Should see fewer (or zero) dropped packets
```

Example:

```bash
mininet> updatelink h1 h2 bw=10 max_queue_size=1000

(10.00Mbit) (10.00Mbit) Updated link between h1 and h2 with bw=10.0, max_queue_size=1000

mininet> h1 iperf -c h2 -P 4 -t 30 &

[ ID] Interval       Transfer     Bandwidth
[  1] 0.0000-30.7704 sec  8.63 MBytes  2.35 Mbits/sec
[  3] 0.0000-30.8669 sec  8.88 MBytes  2.41 Mbits/sec
[  2] 0.0000-31.0137 sec  8.75 MBytes  2.37 Mbits/sec
[  4] 0.0000-31.0462 sec  9.00 MBytes  2.43 Mbits/sec
[SUM] 0.0000-30.5481 sec  35.3 MBytes  9.68 Mbits/sec
[ CT] final connect times (min/avg/max/stdev) = 0.084/0.225/0.549/0.218 ms (tot/err) = 4/0

mininet> h1 tc -s qdisc show dev h1-eth0

------------------------------------------------------------
Client connecting to 192.168.12.2, TCP port 5001
TCP window size: 85.3 KByte (default)
------------------------------------------------------------
[  4] local 192.168.12.1 port 53302 connected with 192.168.12.2 port 5001
[  1] local 192.168.12.1 port 53270 connected with 192.168.12.2 port 5001
[  2] local 192.168.12.1 port 53286 connected with 192.168.12.2 port 5001
[  3] local 192.168.12.1 port 53292 connected with 192.168.12.2 port 5001
qdisc htb 5: root refcnt 5 r2q 10 default 0x1 direct_packets_stat 0 direct_qlen 1000
 Sent 92557918 bytes 61195 pkt (dropped 0, overlimits 29518 requeues 0) 
 backlog 24224b 8p requeues 0
qdisc netem 10: parent 5:1 limit 1000
 Sent 92557918 bytes 61195 pkt (dropped 0, overlimits 0 requeues 0) 
 backlog 24224b 8p requeues 0
```

### Monitor Traffic Control Settings
```bash
# Check current tc configuration on interfaces
mininet> h1 tc qdisc show dev h1-eth0
mininet> h2 tc qdisc show dev h2-eth0

# Example
mininet> updatelink h1 h2 bw=456 max_queue_size=123 delay=200ms

(456.00Mbit 200ms delay) (456.00Mbit 200ms delay) Updated link between h1 and h2 with bw=456.0, max_queue_size=123, delay=200ms

mininet> h1 tc qdisc show dev h1-eth0

qdisc htb 5: root refcnt 5 r2q 10 default 0x1 direct_packets_stat 0 direct_qlen 1000
qdisc netem 10: parent 5:1 limit 123 delay 200ms
```

### Continuous Monitoring
```bash
# Open a new terminal window for the host you want to monitor
mininet> xterm h1

# Find the IP address of the other host.
# (Outside the Mininet CLI, hostnames like h1/h2 cannot be resolved.)
mininet> h2 ifconfig
# Example: inet 192.168.12.2

# From the h1 terminal, run a continuous ping to the target host
$ ping 192.168.12.2 &

# Back in the Mininet CLI, update link parameters and watch the effect
mininet> updatelink h1 h2 delay=100ms
mininet> updatelink h1 h2 delay=200ms
mininet> updatelink h1 h2 delay=200ms loss=20
```

## Expected Results

- **Delay**: RTT should be approximately 2x the delay value (each way)
- **Loss**: Should see corresponding packet drops in ping/iperf
- **Bandwidth**: Throughput should be close to (but not exceed) the limit
- **Queue Size**: Small queues may cause more drops under high load
