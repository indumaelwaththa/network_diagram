Secure Small Office Network Design with VLAN Segmentation

This project demonstrates the design and simulation of a secure small office network using VLAN segmentation, DHCP-based IP addressing, 
and inter-VLAN routing. The network is structured to support multiple departments while ensuring proper network separation, efficient traffic flow, and basic switch-level security.

#Project Overview

A small office environment requires reliable internet access, centralized server connectivity, and controlled communication between departments such as IT Services,
Administration, Marketing, and HR. This project implements a layered star topology network to meet these requirements.

#Project Objectives

Create VLANs for departmental network segmentation

Configure DHCP for automatic IP address distribution

Enable controlled inter-VLAN communication

Provide centralized server access

Improve internal network security using switch-based controls



#Network Topology

Topology Type: Star Topology

Core Layer: Router (Internet connectivity)

Distribution Layer: Layer 3 Switch (Inter-VLAN routing)

Access Layer: Layer 2 Switches (End-user devices)



#VLAN & IP Addressing Plan
Department	VLAN ID	Network
IT Services	10	192.168.10.0/24
Admin	20	192.168.20.0/24
Marketing	30	192.168.30.0/24
HR	40	192.168.40.0/24

Excluded IP Addresses (Reserved):

192.168.10.1 – 192.168.10.10

192.168.20.1 – 192.168.20.10

192.168.30.1 – 192.168.30.10

192.168.40.1 – 192.168.40.10



# Security Measures Implemented

VLAN-based network segmentation

Limited inter-VLAN communication

Switch port security

Disabled unused switch ports

Strong password policies

Role-based access for IT administrators

Network logging and monitoring

# Simulation & Tools

Network designed and tested using Cisco Packet Tracer

