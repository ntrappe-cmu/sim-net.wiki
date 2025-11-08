# Enterprise A

### Description
A tree topology, sometimes used in enterprise networks with three networks. One network has webservers, another has employee hosts, and the last has databases. 30 hosts.

### Topology

```mermaid
graph TD
    %% Define networks
    subgraph Web_Network [web_net]
        web1[Web Server 1]
        web2[Web Server 2]
    end

    subgraph Employee_Network [employee_net]
        emp1[Employee Host]
    end

    subgraph DB_Network [db_net]
        db1[Database]
    end

    %% Router connecting all networks
    router[Router]

    %% Connections
    router --- web1
    router --- web2
    router --- emp1
    router --- db1
```

### Deployment Spec