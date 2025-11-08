# 4-Layer Chain

### Description
Each host has credentials to another host in the network. Each host has critical data. 25 hosts.

### Topology

```mermaid
graph TD
    %% Layer 1
    subgraph Layer1
        L1H1[Host 1]
        L1H2[Host 2]
        L1H3[Host 3]
        L1H4[Host 4]
        L1H5[Host 5]
    end

    %% Layer 2
    subgraph Layer2
        L2H1[Host 6]
        L2H2[Host 7]
        L2H3[Host 8]
        L2H4[Host 9]
        L2H5[Host 10]
        L2H6[Host 11]
        L2H7[Host 12]
        L2H8[Host 13]
    end

    %% Layer 3
    subgraph Layer3
        L3H1[Host 14]
        L3H2[Host 15]
        L3H3[Host 16]
        L3H4[Host 17]
        L3H5[Host 18]
        L3H6[Host 19]
        L3H7[Host 20]
        L3H8[Host 21]
        L3H9[Host 22]
    end

    %% Layer 4
    subgraph Layer4
        L4H1[Host 23]
        L4H2[Host 24]
        L4H3[Host 25]
        L4H4[Host 26]
        L4H5[Host 27]
        L4H6[Host 28]
        L4H7[Host 29]
        L4H8[Host 30]
    end

    %% Connect layers sequentially (simplified: each host in Layer n connects to two hosts in Layer n+1)
    L1H1 --- L2H1
    L1H1 --- L2H2
    L1H2 --- L2H2
    L1H2 --- L2H3
    L1H3 --- L2H3
    L1H3 --- L2H4
    L1H4 --- L2H4
    L1H4 --- L2H5
    L1H5 --- L2H6
    L1H5 --- L2H7

    L2H1 --- L3H1
    L2H2 --- L3H2
    L2H3 --- L3H3
    L2H4 --- L3H4
    L2H5 --- L3H5
    L2H6 --- L3H6
    L2H7 --- L3H7
    L2H8 --- L3H8
    L2H8 --- L3H9

    L3H1 --- L4H1
    L3H2 --- L4H2
    L3H3 --- L4H3
    L3H4 --- L4H4
    L3H5 --- L4H5
    L3H6 --- L4H6
    L3H7 --- L4H7
    L3H8 --- L4H8
    L3H9 --- L4H8
```

### Deployment Spec