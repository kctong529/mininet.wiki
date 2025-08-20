# Interim Report: Customizing Link Parameters in Mininet

## 1. Background

Mininet already supports setting individual link parameters via its Python API. This makes it straightforward to configure bandwidth, delay, loss, and other properties on a per-link basis. However, the current Mininet CLI has significant limitations in this area.


## 2. Setting Individual Link Parameters in Python

The most reliable way to configure custom link parameters is through Mininet’s Python API using `addLink()` together with `TCLink`.

### Example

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


## 3. Key Requirements

When using traffic control parameters, remember:

* You must specify `link=TCLink` when creating the Mininet instance.
* TCLink relies on Linux’s **tc utility**, enabling bandwidth limits, delay, packet loss, and queue control.


## 4. Supported Parameters

Each link can be configured with:

* **Bandwidth** (`bw`), e.g., `bw=10` (Mbps)
* **Delay** (`delay`), e.g., `delay='5ms'`
* **Packet loss** (`loss`), e.g., `loss=1` (1% drop rate)
* **Queue length** (`max_queue_size`), maximum queue size
* **Jitter**, variation in delay


## 5. Limitations of the Current CLI

The default Mininet CLI does not support setting per-link parameters directly. Current limitations include:

1. **Startup (command-line flags)**
   You can set global link parameters (e.g., `--link tc,bw=10,delay=10ms`) when starting Mininet, but these apply to *all* links.

2. **Interactive CLI**
   The interactive prompt (`mininet>`) does not provide an `addlink` command with parameter support by default.


## 6. Possible CLI Extension

To overcome these limitations, we could extend `mininet/cli.py` with a custom `addlink` command, for example:

```python
def do_addlink(self, line):
    """Add a link with custom parameters
    Usage: addlink node1 node2 [bw=X] [delay=Xms] [loss=X%]
    """
    args = line.split()
    if len(args) < 2:
        error('Usage: addlink node1 node2 [parameters]\n')
        return
    
    ...

    # Parse parameters and create link
    link = self.mn.addLink(node1, node2, **params)
```

This would enable runtime creation of links with specific parameters directly from the CLI.

## 7. Practical Examples

Below are excerpts from CLI usage showing default behavior and extended functionality with `addlink`:

### Default CLI (no per-link parameters)

```bash
$ sudo mn --custom aalto/three_hosts.py --topo justhost --link tc
...
mininet> nodes
available nodes are: c0 h1 h2
mininet> links
# No individual link customization possible here
```

### Extended CLI with `addlink`

```bash
mininet> addlink h1 h2
Added link between h1 and h2
Configured h1 interface with 192.168.12.1/30
Configured h2 interface with 192.168.12.2/30
mininet> iperf h1 h2
*** Results: ['123.8 Gbits/sec', '123.8 Gbits/sec']
```

```bash
mininet> addlink h1 h2 bw=10
(10.00Mbit) (10.00Mbit) Added link between h1 and h2
...
*** Results: ['9.5 Mbits/sec', '9.5 Mbits/sec']
```
