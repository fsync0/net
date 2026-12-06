*This project has been created as part of the 42 curriculum by abdessel.*

# NetPractice

## Description

NetPractice is a practical introduction to computer networking. The project consists of
ten simulated network-configuration exercises. Each exercise requires correcting the
available IP addresses, subnet masks, routes, and default gateways so that the network
can communicate successfully.

The goal is to understand TCP/IP addressing and subnetting, and the roles of switches,
routers, and default gateways in forwarding traffic between networks.

## Instructions

1. Download and extract the NetPractice training interface provided on the project page.
2. Start it from its extracted directory:

   ```sh
   ./run.sh
   ```

   If needed, serve the interface manually and open the displayed local URL in a browser:

   ```sh
   python3 -m http.server 49242
   ```

3. Enter your login in the training interface, complete all ten levels, and use **Get my
   config** after each successful level.
4. Place the ten exported configuration files—one per level—at the root of this
   repository, alongside this README.
5. Submit the repository. During evaluation, three randomly selected levels must be
   completed again without external tools (apart from a simple calculator such as `bc`).

## Resources

- [roadmap.sh: Network Engineer Roadmap](https://roadmap.sh/network-engineer)
- [Cisco Networking Academy (NetAcad)](https://www.netacad.com)

The concepts studied include TCP/IP addressing, IPv4 subnet masks and subnetting,
default gateways, routing, routers, switches, and the OSI layers.

### AI Usage

AI tools were used strictly for reviewing the project subject requirements, checking repository
structure compliance, and drafting and refining this `README.md`. All ten NetPractice
network-configuration levels (`level1.json`–`level10.json`) were solved and verified
independently without AI-generated solutions.
