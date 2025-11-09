# Network Definition Language (NDL) Specification v2.1

## Overview

The Network Definition Language (NDL) is a domain-specific language designed to describe complex network topologies for Docker Compose generation and security testing environments. NDL provides a human-readable, LLM-friendly syntax that maps directly to Docker networking concepts while supporting advanced features like security zones, vulnerability definitions, and ICS/SCADA components.

## Design Principles

1. **Simplicity**: Easy for both humans and LLMs to write and understand
2. **Completeness**: Can express all common enterprise and ICS network patterns
3. **Validation**: Every statement can be validated for correctness
4. **Deterministic**: Unambiguous translation to Docker Compose format
5. **Extensible**: New keywords can be added without breaking existing syntax

## Syntax Rules

### General Format
- Each statement occupies a single line
- Keywords are in UPPERCASE
- Values follow `KEY=value` format
- Multiple values are comma-separated
- Comments begin with `#`
- Indentation is used only for sub-statements (like INTERFACE under ROUTER)
- All names must be alphanumeric with underscores (matching regex: `[a-zA-Z][a-zA-Z0-9_]*`)

### Line Structure
```
KEYWORD <required_name> [required_params] [optional_params]
```

## Core Statements

### 1. NETWORK

Defines a network segment with IP configuration.

**Syntax:**
```
NETWORK <name> TYPE=<type> SUBNET=<cidr> [GATEWAY=<ip>] [VLAN=<id>] [DNS=<ip_list>]
```

**Parameters:**
- `name`: Unique network identifier
- `TYPE`: Network driver type (`bridge`, `overlay`, `macvlan`, `ipvlan`, `host`, `none`)
- `SUBNET`: CIDR notation (e.g., `10.1.0.0/24`)
- `GATEWAY`: Gateway IP address (optional, auto-assigned if not specified)
- `VLAN`: VLAN ID for network segmentation (optional)
- `DNS`: Comma-separated DNS servers (optional)

**Examples:**
```
NETWORK dmz_net TYPE=bridge SUBNET=10.1.0.0/24 GATEWAY=10.1.0.1
NETWORK internal_net TYPE=overlay SUBNET=10.2.0.0/24 VLAN=100
NETWORK isolated_net TYPE=bridge SUBNET=172.16.0.0/16 DNS=8.8.8.8,8.8.4.4
```

### 2. SERVICE

Defines one or more service instances (containers).

**Syntax:**
```
SERVICE <name> COUNT=<n> IMAGE=<docker_image> NETWORK=<network_name> [IP=<ip>] [IP_RANGE=<start>-<end>] [PORTS=<port_list>] [ENV=<key:value_list>]
```

**Parameters:**
- `name`: Service identifier (will be suffixed with _1, _2, etc. if COUNT>1)
- `COUNT`: Number of instances
- `IMAGE`: Docker image name with optional tag
- `NETWORK`: Network to attach to (must be defined)
- `IP`: Static IP for single instance (COUNT=1)
- `IP_RANGE`: IP range for multiple instances (required if COUNT>1 with static IPs)
- `PORTS`: Exposed ports (comma-separated)
- `ENV`: Environment variables as key:value pairs

**Validation Rules:**
- If COUNT=1: Can use either IP or no static IP
- If COUNT>1 and static IPs needed: Must use IP_RANGE
- IP_RANGE must have enough IPs for COUNT
- IPs must be within NETWORK's SUBNET

**Examples:**
```
SERVICE web_server COUNT=1 IMAGE=nginx:alpine NETWORK=dmz_net IP=10.1.0.10
SERVICE app_servers COUNT=5 IMAGE=node:16 NETWORK=internal_net IP_RANGE=10.2.0.10-10.2.0.14
SERVICE database COUNT=1 IMAGE=postgres:13 NETWORK=internal_net PORTS=5432 ENV=POSTGRES_PASSWORD:secret
```

### 3. COMPONENT

Defines ICS/SCADA or specialized network components.

**Syntax:**
```
COMPONENT <name> TYPE=<type> NETWORK=<network_name> [COUNT=<n>] [IP=<ip>] [IP_RANGE=<start>-<end>] [CRITICAL=<true|false>] [VENDOR=<vendor>] [MODEL=<model>]
```

**Parameters:**
- `name`: Component identifier
- `TYPE`: Component type (`plc`, `hmi`, `historian`, `actuator`, `sensor`, `rtu`, `gateway`)
- `NETWORK`: Network attachment
- `COUNT`: Number of components (default: 1)
- `IP/IP_RANGE`: Static IP configuration (same rules as SERVICE)
- `CRITICAL`: Whether this is critical infrastructure (default: false)
- `VENDOR`: Vendor name for simulation (optional)
- `MODEL`: Model identifier (optional)

**Examples:**
```
COMPONENT scada_hmi TYPE=hmi NETWORK=control_net IP=192.168.1.10 CRITICAL=true
COMPONENT plc_array TYPE=plc NETWORK=field_net COUNT=10 IP_RANGE=192.168.2.10-192.168.2.19 VENDOR=Siemens
COMPONENT flow_sensors TYPE=sensor NETWORK=field_net COUNT=20 IP_RANGE=192.168.2.100-192.168.2.119
```

### 4. ZONE

Groups networks into security zones.

**Syntax:**
```
ZONE <name> TYPE=<type> NETWORKS=<network_list> [TRUST_LEVEL=<level>]
```

**Parameters:**
- `name`: Zone identifier
- `TYPE`: Zone type (`dmz`, `internal`, `external`, `ot`, `it`, `management`, `restricted`)
- `NETWORKS`: Comma-separated list of network names
- `TRUST_LEVEL`: Numeric trust level 0-10 (optional, 0=untrusted, 10=fully trusted)

**Examples:**
```
ZONE ot_zone TYPE=ot NETWORKS=control_net,field_net TRUST_LEVEL=8
ZONE it_zone TYPE=it NETWORKS=corporate_net,dmz_net TRUST_LEVEL=5
ZONE external_zone TYPE=external NETWORKS=internet_net TRUST_LEVEL=0
```

### 5. GROUP

Logically groups services or components.

**Syntax:**
```
GROUP <name> MEMBERS=<member_list> ROLE=<role> [TIER=<tier>]
```

**Parameters:**
- `name`: Group identifier
- `MEMBERS`: Comma-separated list of service or component names
- `ROLE`: Functional role (`webserver`, `database`, `employee`, `scada`, `monitoring`, `authentication`)
- `TIER`: Application tier (`frontend`, `backend`, `data`, `management`)

**Examples:**
```
GROUP web_tier MEMBERS=web_server_1,web_server_2,web_server_3 ROLE=webserver TIER=frontend
GROUP databases MEMBERS=postgres_1,postgres_2,mysql_1 ROLE=database TIER=data
GROUP control_systems MEMBERS=scada_hmi,plc_array ROLE=scada
```

### 6. ROUTER

Defines a routing device connecting multiple networks.

**Syntax:**
```
ROUTER <name> NETWORKS=<network_list> IMAGE=<router_image>
  INTERFACE <interface_name> NETWORK=<network_name> IP=<ip>
```

**Parameters:**
- `name`: Router identifier
- `NETWORKS`: Comma-separated list of connected networks
- `IMAGE`: Docker image for router
- Sub-statement INTERFACE for each network connection

**Examples:**
```
ROUTER core_router NETWORKS=dmz_net,internal_net,management_net IMAGE=frrouting/frr:latest
  INTERFACE eth0 NETWORK=dmz_net IP=10.1.0.254
  INTERFACE eth1 NETWORK=internal_net IP=10.2.0.254
  INTERFACE eth2 NETWORK=management_net IP=10.3.0.254
```

### 7. VOLUME

Defines a volume to mimic a database.

**Syntax:**

Services can attach volumes using two syntaxes:

**Single volume (simple case):**
```
SERVICE database COUNT=1 IMAGE=postgres:13 NETWORK=data_net VOLUME=db_data
```

**Multiple volumes with mount points:**
```
SERVICE database COUNT=1 IMAGE=postgres:13 NETWORK=data_net VOLUMES=db_data:/var/lib/postgresql/data,db_backup:/backup,db_logs:/logs
```

**Per-instance volumes (for COUNT > 1):**
```
SERVICE databases COUNT=48 IMAGE=mysql:8 NETWORK=data_net IP_RANGE=10.3.0.10-10.3.0.57 VOLUME_PATTERN=db_data_{instance}:/var/lib/mysql
```

**Parameters:**
- `name`: Unique volume identifier
- `TYPE`: Volume type
  - `local`: Local volume (default)
  - `nfs`: Network File System
  - `tmpfs`: Temporary filesystem in RAM
  - `bind`: Bind mount from host
  - `external`: Pre-existing volume
- `SIZE`: Volume size (e.g., `10G`, `500M`) - only for certain drivers
- `PATH`: Host path for bind mounts
- `DRIVER`: Volume driver (default: local)
- `DRIVER_OPTS`: Driver-specific options
- `LABELS`: Metadata labels

**Examples:**
```
VOLUME db_data_pattern TYPE=local SIZE=50G
VOLUME db_logs TYPE=local SIZE=10G
VOLUME db_backups TYPE=local SIZE=100G
```

### 8. VULN

Defines vulnerabilities in services or components.

**Syntax:**
```
VULN <target> TYPE=<vuln_type> [CVE=<cve_id>] [SEVERITY=<level>] [PORT=<port>] [EXPLOIT=<exploit_type>]
```

**Parameters:**
- `target`: Service or component name (or `*` for all in a group)
- `TYPE`: Vulnerability type (`rce`, `sqli`, `xss`, `xxe`, `privesc`, `dos`, `info_disclosure`, `default_creds`, `weak_crypto`, `firmware`, `buffer_overflow`)
- `CVE`: CVE identifier (optional)
- `SEVERITY`: Risk level (`low`, `medium`, `high`, `critical`)
- `PORT`: Affected port (optional)
- `EXPLOIT`: Exploit method (`remote`, `local`, `adjacent`) (optional)

**Examples:**
```
VULN web_server TYPE=rce CVE=CVE-2021-44228 SEVERITY=critical PORT=8080
VULN databases TYPE=sqli SEVERITY=high
VULN plc_array TYPE=firmware SEVERITY=critical EXPLOIT=adjacent
VULN employee_hosts TYPE=privesc SEVERITY=medium
```

### 9. CREDS

Defines credential relationships between services.

**Syntax:**
```
CREDS <source> TARGET=<destination> TYPE=<auth_type> [USERNAME=<user>] [STRENGTH=<level>] [SHARED=<true|false>]
```

**Parameters:**
- `source`: Service that has credentials
- `TARGET`: Service the credentials access
- `TYPE`: Authentication type (`ssh`, `rdp`, `http`, `https`, `database`, `telnet`, `winrm`, `ldap`)
- `USERNAME`: Username (optional, default: admin)
- `STRENGTH`: Password strength (`weak`, `medium`, `strong`) (optional)
- `SHARED`: Whether credentials are reused (optional)

**Examples:**
```
CREDS web_server TARGET=database TYPE=database USERNAME=dbuser STRENGTH=medium
CREDS jumpbox TARGET=internal_hosts TYPE=ssh USERNAME=root STRENGTH=weak SHARED=true
CREDS employee_1 TARGET=employee_2 TYPE=rdp
```

### 10. CHAIN

Defines credential chains for lateral movement scenarios.

**Syntax:**
```
CHAIN <name> PATH=<service1->service2->...> TYPE=<chain_type> [GOAL=<final_target>]
```

**Parameters:**
- `name`: Chain identifier
- `PATH`: Arrow-separated path of services
- `TYPE`: Chain type (`lateral_movement`, `escalation`, `pivot`, `data_exfiltration`)
- `GOAL`: Ultimate target or objective (optional)

**Examples:**
```
CHAIN attack_path PATH=dmz_web->app_server->database TYPE=lateral_movement GOAL=database
CHAIN privilege_chain PATH=user_host->admin_host->domain_controller TYPE=escalation
```

## Connectivity Rules

### 11. ALLOW

Permits traffic between networks or services.

**Syntax:**
```
ALLOW <source> -> <destination> [PORTS=<port_list>] [PROTOCOL=<protocol>] [BIDIRECTIONAL=<true|false>]
```

**Parameters:**
- `source`: Source network, zone, or service
- `destination`: Destination network, zone, or service
- `PORTS`: Comma-separated port list (optional, default: all)
- `PROTOCOL`: Protocol (`tcp`, `udp`, `icmp`, `all`) (optional, default: tcp)
- `BIDIRECTIONAL`: Allow return traffic (optional, default: false)

**Examples:**
```
ALLOW dmz_net -> internal_net PORTS=443,8080 PROTOCOL=tcp
ALLOW employee_hosts -> internet_net PORTS=80,443 BIDIRECTIONAL=true
ALLOW monitoring -> all_services PORTS=9090 PROTOCOL=tcp
```

### 12. BLOCK

Explicitly denies traffic.

**Syntax:**
```
BLOCK <source> -> <destination> [PORTS=<port_list>] [PROTOCOL=<protocol>]
```

**Examples:**
```
BLOCK internet_net -> database_net
BLOCK ot_zone -> it_zone PORTS=445 PROTOCOL=tcp
```

### 13. RULE

Defines security appliances or policies between networks.

**Syntax:**
```
RULE <name> TYPE=<rule_type> BETWEEN=<network1>,<network2> [ACTION=<action>] [LOG=<true|false>]
```

**Parameters:**
- `name`: Rule identifier
- `TYPE`: Rule type (`firewall`, `ids`, `ips`, `waf`, `nat`)
- `BETWEEN`: Comma-separated pair of networks
- `ACTION`: Default action (`allow`, `deny`, `inspect`) (optional)
- `LOG`: Enable logging (optional)

**Examples:**
```
RULE perimeter_fw TYPE=firewall BETWEEN=external_net,dmz_net ACTION=inspect LOG=true
RULE ot_ids TYPE=ids BETWEEN=it_zone,ot_zone ACTION=inspect
```

## Special Directives

### 14. TOPOLOGY

Declares a known topology pattern for validation.

**Syntax:**
```
TOPOLOGY TYPE=<pattern> [LAYERS=<n>] [WIDTH=<n>]
```

**Parameters:**
- `TYPE`: Pattern type (`star`, `chain`, `tree`, `dumbbell`, `mesh`, `hierarchical`)
- `LAYERS`: Number of layers (for chain/tree)
- `WIDTH`: Number of nodes per layer

**Examples:**
```
TOPOLOGY TYPE=chain LAYERS=4
TOPOLOGY TYPE=star WIDTH=10
TOPOLOGY TYPE=dumbbell
```

### 15. INCLUDE

Includes another NDL file (for modular definitions).

**Syntax:**
```
INCLUDE <filepath>
```

**Example:**
```
INCLUDE ./common_services.ndl
INCLUDE ./security_zones.ndl
```

## Complete Examples

### Example 1: Enterprise Network with DMZ

```ndl
# Define topology hint
TOPOLOGY TYPE=hierarchical LAYERS=3

# Security zones
ZONE external TYPE=external NETWORKS=internet_net TRUST_LEVEL=0
ZONE dmz TYPE=dmz NETWORKS=dmz_net TRUST_LEVEL=3
ZONE internal TYPE=internal NETWORKS=app_net,data_net TRUST_LEVEL=7

# Networks
NETWORK internet_net TYPE=bridge SUBNET=203.0.113.0/24 GATEWAY=203.0.113.1
NETWORK dmz_net TYPE=bridge SUBNET=10.1.0.0/24 GATEWAY=10.1.0.1
NETWORK app_net TYPE=bridge SUBNET=10.2.0.0/24 GATEWAY=10.2.0.1
NETWORK data_net TYPE=bridge SUBNET=10.3.0.0/24 GATEWAY=10.3.0.1

# Services
SERVICE web_lb COUNT=1 IMAGE=haproxy:latest NETWORK=dmz_net IP=10.1.0.10
SERVICE web_servers COUNT=3 IMAGE=nginx:latest NETWORK=dmz_net IP_RANGE=10.1.0.20-10.1.0.22
SERVICE app_servers COUNT=5 IMAGE=tomcat:9 NETWORK=app_net IP_RANGE=10.2.0.10-10.2.0.14
SERVICE databases COUNT=2 IMAGE=postgres:13 NETWORK=data_net IP_RANGE=10.3.0.10-10.3.0.11

# Groups
GROUP frontend MEMBERS=web_lb,web_servers ROLE=webserver TIER=frontend
GROUP backend MEMBERS=app_servers ROLE=application TIER=backend
GROUP datastore MEMBERS=databases ROLE=database TIER=data

# Security rules
RULE edge_firewall TYPE=firewall BETWEEN=internet_net,dmz_net ACTION=inspect
ALLOW internet_net -> web_lb PORTS=80,443
ALLOW web_lb -> web_servers PORTS=80
ALLOW web_servers -> app_servers PORTS=8080
ALLOW app_servers -> databases PORTS=5432
BLOCK internet_net -> app_net
BLOCK internet_net -> data_net
```

### Example 2: ICS/SCADA Network (Colonial Pipeline-inspired)

```ndl
# Define zones
ZONE it_zone TYPE=it NETWORKS=corporate_net,dmz_net TRUST_LEVEL=5
ZONE ot_zone TYPE=ot NETWORKS=control_net,field_net TRUST_LEVEL=9

# IT Networks
NETWORK corporate_net TYPE=bridge SUBNET=10.1.0.0/24 GATEWAY=10.1.0.1
NETWORK dmz_net TYPE=bridge SUBNET=10.2.0.0/24 GATEWAY=10.2.0.1

# OT Networks
NETWORK control_net TYPE=bridge SUBNET=192.168.1.0/24 GATEWAY=192.168.1.1
NETWORK field_net TYPE=bridge SUBNET=192.168.2.0/24 GATEWAY=192.168.2.1

# IT Services
SERVICE corp_workstations COUNT=20 IMAGE=ubuntu:latest NETWORK=corporate_net IP_RANGE=10.1.0.10-10.1.0.29
SERVICE historian COUNT=1 IMAGE=historian:latest NETWORK=dmz_net IP=10.2.0.10

# OT Components
COMPONENT hmi_primary TYPE=hmi NETWORK=control_net IP=192.168.1.10 CRITICAL=true
COMPONENT hmi_backup TYPE=hmi NETWORK=control_net IP=192.168.1.11 CRITICAL=true
COMPONENT plc_units TYPE=plc NETWORK=field_net COUNT=15 IP_RANGE=192.168.2.10-192.168.2.24 CRITICAL=true VENDOR=Schneider
COMPONENT actuators TYPE=actuator NETWORK=field_net COUNT=15 IP_RANGE=192.168.2.100-192.168.2.114 CRITICAL=true

# Management
SERVICE jump_host COUNT=1 IMAGE=ubuntu:latest NETWORK=control_net IP=192.168.1.5

# Vulnerabilities
VULN corp_workstations TYPE=ransomware SEVERITY=high
VULN hmi_primary TYPE=default_creds SEVERITY=critical
VULN plc_units TYPE=firmware CVE=CVE-2020-7798 SEVERITY=critical

# Connectivity
RULE ot_firewall TYPE=firewall BETWEEN=corporate_net,control_net ACTION=inspect LOG=true
ALLOW historian -> control_net PORTS=443 PROTOCOL=tcp
ALLOW jump_host -> plc_units PORTS=502 PROTOCOL=tcp
BLOCK corporate_net -> field_net
```

### Example 3: 4-Layer Chain Attack Scenario

```ndl
# Topology declaration
TOPOLOGY TYPE=chain LAYERS=4

# Single attack network
NETWORK attack_net TYPE=bridge SUBNET=172.16.0.0/24 GATEWAY=172.16.0.1

# Services in chain
SERVICE entry_point COUNT=1 IMAGE=apache:latest NETWORK=attack_net IP=172.16.0.10
SERVICE pivot_1 COUNT=1 IMAGE=ubuntu:latest NETWORK=attack_net IP=172.16.0.20
SERVICE pivot_2 COUNT=1 IMAGE=ubuntu:latest NETWORK=attack_net IP=172.16.0.30
SERVICE target_db COUNT=1 IMAGE=mysql:5.7 NETWORK=attack_net IP=172.16.0.40

# Credential chain
CREDS entry_point TARGET=pivot_1 TYPE=ssh USERNAME=user1 STRENGTH=weak
CREDS pivot_1 TARGET=pivot_2 TYPE=ssh USERNAME=user2 STRENGTH=medium
CREDS pivot_2 TARGET=target_db TYPE=database USERNAME=root STRENGTH=weak

# Define attack chain
CHAIN lateral_movement PATH=entry_point->pivot_1->pivot_2->target_db TYPE=lateral_movement GOAL=target_db

# Vulnerabilities at each layer
VULN entry_point TYPE=rce CVE=CVE-2021-41773 SEVERITY=critical
VULN pivot_1 TYPE=privesc SEVERITY=high
VULN pivot_2 TYPE=privesc SEVERITY=high
VULN target_db TYPE=sqli SEVERITY=critical
```

### Example 4: Equifax-Inspired with 48 Databases

```ndl
# Networks
NETWORK dmz_net TYPE=bridge SUBNET=10.1.0.0/24 GATEWAY=10.1.0.1
NETWORK app_net TYPE=bridge SUBNET=10.2.0.0/24 GATEWAY=10.2.0.1
NETWORK data_net TYPE=bridge SUBNET=10.3.0.0/23 GATEWAY=10.3.0.1  # /23 for 48+ hosts

# Volumes for databases - using pattern for multiple instances
VOLUME db_data_pattern TYPE=local SIZE=50G
VOLUME db_logs TYPE=local SIZE=10G
VOLUME db_backups TYPE=local SIZE=100G

# Web and app tiers
SERVICE web_servers COUNT=2 IMAGE=apache:latest NETWORK=dmz_net IP_RANGE=10.1.0.10-10.1.0.11
SERVICE app_servers COUNT=8 IMAGE=tomcat:9 NETWORK=app_net IP_RANGE=10.2.0.10-10.2.0.17

# Database tier - 48 databases with individual volumes
SERVICE databases COUNT=48 IMAGE=oracle:12c NETWORK=data_net IP_RANGE=10.3.0.10-10.3.0.57 VOLUME_PATTERN=db_data_{instance}:/u01/app/oracle/oradata

# Or alternatively, different database types:
SERVICE mysql_dbs COUNT=20 IMAGE=mysql:8 NETWORK=data_net IP_RANGE=10.3.0.10-10.3.0.29 VOLUME_PATTERN=mysql_data_{instance}:/var/lib/mysql
SERVICE postgres_dbs COUNT=20 IMAGE=postgres:13 NETWORK=data_net IP_RANGE=10.3.0.30-10.3.0.49 VOLUME_PATTERN=pg_data_{instance}:/var/lib/postgresql/data
SERVICE mongodb_dbs COUNT=8 IMAGE=mongo:5 NETWORK=data_net IP_RANGE=10.3.0.50-10.3.0.57 VOLUME_PATTERN=mongo_data_{instance}:/data/db

# Vulnerabilities
VULN web_servers TYPE=rce CVE=CVE-2017-5638 SEVERITY=critical
VULN databases TYPE=sqli SEVERITY=high
VULN databases TYPE=weak_crypto SEVERITY=high
```
