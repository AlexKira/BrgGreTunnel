# BrgGreTunnel

Linux GRE tunneling toolkit for policy-based routing, traffic steering, and NAT gateway configuration.

The project provides automation scripts for building Linux-based GRE network paths with packet marking, custom routing tables, firewall rules, and selective traffic forwarding.

## Overview

The toolkit configures Linux servers to route traffic through GRE tunnels based on destination policies.

Traffic flow:

VPN interface → iptables mangle → fwmark → policy routing → GRE tunnel

## Features

* GRE tunnel management
* Policy-based routing with `ip rule`
* Multiple routing tables
* Packet marking with iptables mangle
* Connection mark management with CONNMARK
* Destination-based traffic classification using ipset
* NAT configuration on GRE interfaces
* Firewall forwarding rules
* Network status inspection

## Components

### brggreinput

Policy routing component responsible for:

* traffic classification;
* packet marking;
* route selection;
* GRE tunnel forwarding.

### brggreout

GRE gateway component responsible for:

* GRE endpoint configuration;
* NAT gateway functionality;
* firewall and forwarding rules.

## Technologies

* Linux networking
* GRE tunnels
* iproute2
* iptables
* ipset
* fwmark policy routing
* sysctl
* Bash automation

## Requirements

* Linux
* iproute2
* iptables
* ipset
* curl
* jq
* root privileges

Documentation and examples are being expanded.
