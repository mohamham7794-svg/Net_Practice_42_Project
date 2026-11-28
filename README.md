*This project has been created as part of the 42 curriculum by mohhammo.*

# NetPractice

## Description

NetPractice is a networking exercise designed to introduce the fundamentals of **TCP/IP addressing**. The goal of the project is to fix a series of broken, simulated small-scale networks by correctly configuring the unshaded fields (IP addresses, subnet masks, gateways, and routes) on hosts and routers, so that every host in the diagram can successfully communicate with its target(s).

The project consists of **10 levels**, each presenting a non-functional network topology with one or more communication goals (e.g. `host A` must reach `host C`). For each level, the training interface reports whether the goal is achieved (`OK`) or not (`KO`), along with logs explaining where the packet forwarding fails (missing gateway, invalid IP, no matching route, wrong mask, etc.).

## Instructions

### Running the training interface

1. Download and extract the project archive into a folder of your choice.
2. From that folder, run:
   ```sh
   ./run.sh
   ```
   This launches a local web server and opens the training interface in your default web browser.
3. If `run.sh` does not work, start the server manually:
   ```sh
   python3 -m http.server 49242
   ```
   Then open `http://localhost:49242` in your browser (or whichever port you chose).
4. On the welcome screen, enter your **intranet login** in the "Training" tab and click **Start!** to generate your personal configuration. The "Evaluation" tab can be used to generate a random configuration suitable for evaluations.

### Solving a level

1. Each level displays a network diagram with one or more goals shown at the top of the page.
2. Edit only the **unshaded fields** (IP address, mask, gateway/routes) until the goal(s) reach status `OK`.
3. Use **[Check again]** to verify your configuration.
4. Use **[Get my config]** to export your configuration file for that level — this must be done for every level before moving on.
5. Once a level is solved, click **[Next level]** to continue.

### Exporting and submitting configurations

- There are 10 levels, so 10 configuration files must be exported in total (one per level), using the **[Get my config]** button.
- All 10 exported files must be placed at the **root of the Git repository**.
- Make sure your login was entered in the interface before exporting, as it is used to identify your configuration.

## Resources

Networking concepts studied and applied in this project:

- **TCP/IP addressing** — how IP addresses identify hosts on a network.
- **Subnet masks** — how they define network vs. host portions of an address and delimit broadcast domains.
- **Default gateways** — the role of a gateway in forwarding traffic outside the local subnet.
- **Routers and switches** — how routers interconnect distinct networks and make forwarding decisions based on routing tables, while switches operate within a single network segment.
- **Routing tables / static routes** — how a device decides the next hop for a given destination.
- **OSI model** — particularly Layer 2 (Data Link) and Layer 3 (Network), relevant to switching and routing behavior.

Classic references:
- RFC 791 — Internet Protocol
- RFC 950 — Internet Standard Subnetting Procedure
- Cisco Networking Academy — IP Addressing and Subnetting documentation
- "TCP/IP Illustrated, Volume 1" by W. Richard Stevens

### AI usage

AI (Claude) was used to help draft and structure this README.md file — specifically the Description, Instructions, and Resources sections — based on the project subject's requirements. AI was not used to solve the network configuration levels themselves; each level's IP addressing, subnetting, and routing configuration was worked out and verified manually to ensure full understanding for the defense.