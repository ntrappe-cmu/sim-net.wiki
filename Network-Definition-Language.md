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
- Each statement occupies a single line (except ROUTER which allows indented INTERFACE sub-statements)
- Keywords are in UPPERCASE
- Values follow `KEY=value` format
- Multiple values are comma-separated
- Comments begin with `#`
- Indentation (2 spaces) is used only for INTERFACE sub-statements under ROUTER
- All names must match regex: `[a-zA-Z][a-zA-Z0-9_-]*` (letters, numbers, underscores, hyphens)
- Values containing spaces must be enclosed in double quotes

### Line Structure
```
KEYWORD <required_name> [required_params] [optional_params]
```

### Declaration Order
Statements must appear in this order (forward references NOT permitted):

1. TOPOLOGY (if used)
2. INCLUDE (if used)
3. VOLUME
4. NETWORK
5. SERVICE/COMPONENT
6. ZONE/GROUP (references previously defined items)
7. ROUTER
8. VULN/CREDS/CHAIN
9. ALLOW/BLOCK/RULE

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
NETWORK host_net TYPE=host
```

### 2. SERVICE

Defines one or more service instances (containers).

**Syntax:**
```
SERVICE <name> COUNT=<n> IMAGE=<docker_image> NETWORK=<network_name> [IP=<ip>] [IP_RANGE=<start>-<end>] [PORTS=<port_list>] [ENV=<env_list>] [VOLUME=<volume_name>] [VOLUMES=<vol_list>] [VOLUME_PATTERN=<pattern>]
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
- `VOLUME`: Single volume attachment (mounts to default location)
- `VOLUMES`: Multiple volume attachments with mount points (format: `volume_name=/mount/path`)
- `VOLUME_PATTERN`: Template for per-instance volumes when COUNT>1 (format: `name_{instance}=/mount/path`)

**Validation Rules:**
- If COUNT=1: Can use either IP or no static IP
- If COUNT>1: Creates service_name_1, service_name_2, etc.
- IP_RANGE: Both start and end are INCLUSIVE
- IP_RANGE: start IP must be <= end IP
- IPs must be within NETWORK's SUBNET (excluding network and broadcast addresses)
- Referenced volumes must be defined
- VOLUME_PATTERN only valid when COUNT>1

**Examples:**
```
SERVICE web_server COUNT=1 IMAGE=nginx:alpine NETWORK=dmz_net IP=10.1.0.10
SERVICE app_servers COUNT=5 IMAGE=node:16 NETWORK=internal_net IP_RANGE=10.2.0.10-10.2.0.14
SERVICE database COUNT=1 IMAGE=postgres:13 NETWORK=internal_net PORTS=5432 ENV=POSTGRES_PASSWORD=secret,POSTGRES_USER=admin
SERVICE db_cluster COUNT=3 IMAGE=mysql:8.0 NETWORK=data_net IP_RANGE=10.3.0.10-10.3.0.12 VOLUME_PATTERN=db_{instance}=/var/lib/mysql
SERVICE cache COUNT=1 IMAGE=redis:7 NETWORK=internal_net VOLUMES=cache_data=/data,cache_config=/usr/local/etc/redis
```

### 3. VOLUME

Defines persistent storage volumes for stateful services.

**Syntax:**
```
VOLUME <name> TYPE=<type> [SIZE=<size>] [PATH=<host_path>] [DRIVER=<driver>] [DRIVER_OPTS=<key=value_list>] [LABELS=<key=value_list>]
```

**Paramaters:**
- `name`: Unique volume identifier
- `TYPE`: Volume type (`local`, `nfs`, `tmpfs`, `bind`, `external`)
- `SIZE`: Volume size (e.g., `10G`, `500M`) - only for certain drivers
- `PATH`: Host path for bind mounts
- `DRIVER`: Volume driver (default: local)
- `DRIVER_OPTS`: Driver-specific options (comma-separated key=value pairs)
- `LABELS`: Metadata labels (comma-separated key=value pairs)

**Examples:**
```
VOLUME db_data TYPE=local SIZE=100G
VOLUME shared_config TYPE=nfs PATH=/nfs/config
VOLUME temp_data TYPE=tmpfs SIZE=2G
VOLUME host_logs TYPE=bind PATH=/var/log/app
```

### 4. COMPONENT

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
- `VENDOR`: Vendor name for simulation (use quotes if contains spaces) (optional)
- `MODEL`: Model identifier (optional)

**Examples:**
```
COMPONENT scada_hmi TYPE=hmi NETWORK=control_net IP=192.168.1.10 CRITICAL=true
COMPONENT plc_array TYPE=plc NETWORK=field_net COUNT=10 IP_RANGE=192.168.2.10-192.168.2.19 VENDOR=Siemens
COMPONENT flow_sensors TYPE=sensor NETWORK=field_net COUNT=20 IP_RANGE=192.168.2.100-192.168.2.119
```

### 5. ZONE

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

### 6. GROUP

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

> [!NOTE]
> When referencing services with COUNT>1, use the base name. The parser expands to all instances.

**Examples:**
```
# If SERVICE web_servers COUNT=3 creates web_servers_1, web_servers_2, web_servers_3
GROUP web_tier MEMBERS=web_servers ROLE=webserver TIER=frontend
# Parser internally expands to all instances
```

### 7. ROUTER

Defines a routing device connecting multiple networks. This is the ONLY statement allowing multi-line format.

**Syntax:**
```
ROUTER <name> NETWORKS=<network_list> IMAGE=<router_image>
  INTERFACE <interface_name> NETWORK=<network_name> IP=<ip>
  INTERFACE <interface_name> NETWORK=<network_name> IP=<ip>
```

**Parameters:**
- `name`: Router identifier
- `NETWORKS`: Comma-separated list of connected networks
- `IMAGE`: Docker image for router
- INTERFACE sub-statements (indented 2 spaces) for each network connection

**Examples:**
```
ROUTER core_router NETWORKS=dmz_net,internal_net,management_net IMAGE=frrouting/frr:latest
  INTERFACE eth0 NETWORK=dmz_net IP=10.1.0.254
  INTERFACE eth1 NETWORK=internal_net IP=10.2.0.254
  INTERFACE eth2 NETWORK=management_net IP=10.3.0.254
```

### 8. VULN

Defines vulnerabilities in services or components. These are metadata labels only - they do not generate operational configuration.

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
VULN GROUP:databases TYPE=sqli SEVERITY=high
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
ALLOW web_servers -> databases PORTS=5432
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
- `LOG`: Enable logging (default: false)

**Examples:**
```
RULE perimeter_fw TYPE=firewall BETWEEN=external_net,dmz_net ACTION=inspect LOG=true
```

## Special Directives

### 14. TOPOLOGY

Optional topology hint for validation. Must appear first if used.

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

### Example 1: Enterprise Network with Databases

```ndl
# Topology hint
TOPOLOGY TYPE=hierarchical LAYERS=3

# Volumes for persistent storage
VOLUME db_data TYPE=local SIZE=100G
VOLUME db_logs TYPE=local SIZE=10G
VOLUME web_cache TYPE=tmpfs SIZE=2G

# Networks
NETWORK dmz_net TYPE=bridge SUBNET=10.1.0.0/24 GATEWAY=10.1.0.1
NETWORK app_net TYPE=bridge SUBNET=10.2.0.0/24 GATEWAY=10.2.0.1
NETWORK data_net TYPE=bridge SUBNET=10.3.0.0/24 GATEWAY=10.3.0.1

# Services with corrected ENV format
SERVICE web_servers COUNT=3 IMAGE=nginx:1.21-alpine NETWORK=dmz_net IP_RANGE=10.1.0.10-10.1.0.12 VOLUME=web_cache
SERVICE app_servers COUNT=5 IMAGE=node:16 NETWORK=app_net IP_RANGE=10.2.0.10-10.2.0.14
SERVICE database COUNT=1 IMAGE=postgres:13 NETWORK=data_net IP=10.3.0.10 VOLUMES=db_data=/var/lib/postgresql/data,db_logs=/logs ENV=POSTGRES_PASSWORD=secret,POSTGRES_DB=myapp

# Groups reference base names
GROUP web_tier MEMBERS=web_servers ROLE=webserver TIER=frontend
GROUP app_tier MEMBERS=app_servers ROLE=application TIER=backend
GROUP data_tier MEMBERS=database ROLE=database TIER=data

# Router with indented interfaces
ROUTER core_router NETWORKS=dmz_net,app_net,data_net IMAGE=frrouting/frr:latest
  INTERFACE eth0 NETWORK=dmz_net IP=10.1.0.254
  INTERFACE eth1 NETWORK=app_net IP=10.2.0.254
  INTERFACE eth2 NETWORK=data_net IP=10.3.0.254

# Metadata
VULN web_servers TYPE=rce CVE=CVE-2021-44228 SEVERITY=critical
VULN GROUP:data_tier TYPE=sqli SEVERITY=high

# Connectivity
ALLOW dmz_net -> app_net PORTS=8080 PROTOCOL=tcp
ALLOW app_net -> data_net PORTS=5432 PROTOCOL=tcp
BLOCK dmz_net -> data_net
```

### Example 2: Equifax-Inspired with 48 Databases

```ndl
# Networks - using /23 for 500+ hosts
NETWORK dmz_net TYPE=bridge SUBNET=10.1.0.0/24 GATEWAY=10.1.0.1
NETWORK app_net TYPE=bridge SUBNET=10.2.0.0/24 GATEWAY=10.2.0.1
NETWORK data_net TYPE=bridge SUBNET=10.3.0.0/23 GATEWAY=10.3.0.1

# Volumes - pattern for multiple database instances
VOLUME db_shared_backup TYPE=nfs PATH=/nfs/backup SIZE=1T

# Web and app tiers
SERVICE web_servers COUNT=2 IMAGE=apache:2.4 NETWORK=dmz_net IP_RANGE=10.1.0.10-10.1.0.11
SERVICE app_servers COUNT=8 IMAGE=tomcat:9 NETWORK=app_net IP_RANGE=10.2.0.10-10.2.0.17

# 48 databases with individual volumes using pattern
SERVICE databases COUNT=48 IMAGE=oracle:12c NETWORK=data_net IP_RANGE=10.3.0.10-10.3.0.57 VOLUME_PATTERN=db_{instance}=/u01/app/oracle/oradata ENV=ORACLE_SID=ORCL,ORACLE_PWD=Oracle123

# Groups
GROUP web_tier MEMBERS=web_servers ROLE=webserver
GROUP app_tier MEMBERS=app_servers ROLE=application
GROUP db_tier MEMBERS=databases ROLE=database

# Vulnerabilities
VULN web_servers TYPE=rce CVE=CVE-2017-5638 SEVERITY=critical
VULN GROUP:db_tier TYPE=weak_crypto SEVERITY=high
```

### Example 3: ICS/SCADA Network

```ndl
# Zones
ZONE it_zone TYPE=it NETWORKS=corporate_net,dmz_net TRUST_LEVEL=5
ZONE ot_zone TYPE=ot NETWORKS=control_net,field_net TRUST_LEVEL=9

# Volumes for historian
VOLUME historian_data TYPE=local SIZE=500G
VOLUME scada_logs TYPE=local SIZE=100G

# Networks
NETWORK corporate_net TYPE=bridge SUBNET=10.1.0.0/24 GATEWAY=10.1.0.1
NETWORK dmz_net TYPE=bridge SUBNET=10.2.0.0/24 GATEWAY=10.2.0.1
NETWORK control_net TYPE=bridge SUBNET=192.168.1.0/24 GATEWAY=192.168.1.1
NETWORK field_net TYPE=bridge SUBNET=192.168.2.0/24 GATEWAY=192.168.2.1

# IT Services
SERVICE corp_hosts COUNT=20 IMAGE=ubuntu:22.04 NETWORK=corporate_net IP_RANGE=10.1.0.10-10.1.0.29
SERVICE historian COUNT=1 IMAGE=timescaledb:latest NETWORK=dmz_net IP=10.2.0.10 VOLUME=historian_data

# OT Components
COMPONENT hmi_primary TYPE=hmi NETWORK=control_net IP=192.168.1.10 CRITICAL=true
COMPONENT plc_units TYPE=plc NETWORK=field_net COUNT=15 IP_RANGE=192.168.2.10-192.168.2.24 CRITICAL=true VENDOR=Siemens MODEL=S7-1200
COMPONENT actuators TYPE=actuator NETWORK=field_net COUNT=15 IP_RANGE=192.168.2.100-192.168.2.114 CRITICAL=true

# Router between zones
ROUTER zone_gateway NETWORKS=dmz_net,control_net IMAGE=pfsense:latest
  INTERFACE wan NETWORK=dmz_net IP=10.2.0.254
  INTERFACE lan NETWORK=control_net IP=192.168.1.254

# Security rules
RULE ot_firewall TYPE=firewall BETWEEN=dmz_net,control_net ACTION=inspect LOG=true
ALLOW historian -> control_net PORTS=443 PROTOCOL=tcp
BLOCK corporate_net -> field_net
```
