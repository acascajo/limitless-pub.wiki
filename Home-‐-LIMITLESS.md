# LIMITLESS - LIght-weight MonItoring Tool for Large-Scale distributed System

Welcome to the LIMITLESS Wiki! 


LIMITLESS is an application that collects global system performance metrics and retransmits the data from the nodes to a main server based on a Tree-Based Overlay Network (TBON) to do it efficiently. It is a scalable light-weight monitor that is able to analyse the compute nodes and detect performance-related hazards on the analysed compute nodes. This monitor is designed to provide scalability in two different ways. First, the monitor logic is distributed in a topological-aware configuration. The different monitor components are interconnected using a graph-based scheme that can be mapped to the cluster’s network topology. The second scalability mechanism is aimed to reduce the memory and network monitoring overhead for large-scale platforms. The monitoring daemons (LDMs) process the monitored data by applying in-node filtering that reduces the network traffic based on the predefined tolerance/threshold. Additionally, the monitor includes a heartbeat protocol to detect faulting nodes.

