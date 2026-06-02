# Active-Passive High Availability (HA) Web Cluster

## 📌 Project Overview
This project demonstrates the implementation of a robust, Active-Passive High Availability (HA) Web Cluster using **Pacemaker** and **Corosync**. It ensures zero downtime for web applications by automatically failing over the Virtual IP (VIP) and Apache Web Server to a standby node in the event of a primary node crash.

## 🏗️ Architecture Design
* **Cluster Type:** Active-Passive (2-Node Architecture)
* **Nodes:** `node1` (Primary) and `node2` (Standby) provisioned via Multipass (Ubuntu).
* **Core Engine:** 
  * `Corosync`: Maintains cluster membership and heartbeat signaling.
  * `Pacemaker`: Acts as the Cluster Resource Manager (CRM) to handle automated failovers.
* **Resources Managed:**
  * **Virtual IP (VIP):** A floating IP (`10.50.122.200`) that migrates between nodes.
  * **Apache HTTP Server:** The web application tied strictly to the VIP.

## 🚀 Key Features & Constraints Implemented
1. **Colocation Constraint:** Ensures that the Apache Web Server always runs on the same node as the VIP.
2. **Order Constraint:** Guarantees that the VIP is brought online *before* starting the Web Server to prevent routing errors.
3. **Quorum Management:** Ignored quorum policy (`no-quorum-policy=ignore`) to prevent the split-brain problem and allow the surviving node to function independently in a 2-node setup.
4. **Environment Variables Fix:** Resolved the Ubuntu-specific `/run` vs `/var/run` strict path validation issue for the Apache Pacemaker script.

## 🛠️ Step-by-Step Implementation Guide

### 1. Base Setup
Install Apache and disable default `systemd` management on both nodes:
```bash
sudo apt install apache2 -y
sudo systemctl stop apache2
sudo systemctl disable apache2


#CLUSTER ENGINE INITIALIZATOIN
sudo apt install corosync pacemaker pcs -y
sudo pcs cluster setup my_cluster node1 node2
sudo pcs cluster start --all
sudo pcs cluster enable --all

#RESOURCE ALLOCATION
# Create Virtual IP
sudo pcs resource create my_vip ocf:heartbeat:IPaddr2 ip=10.50.122.200

# Install dependencies for resource agents
sudo apt install resource-agents-extra wget curl -y

# Create Web Resource (with specific Ubuntu path mapping)
sudo pcs resource create my_web ocf:heartbeat:apache httpd=/usr/sbin/apache2 envfiles=/etc/apache2/envvars



#HIGH AVAILABILITY RULES
sudo pcs constraint colocation add my_web with my_vip INFINITY
sudo pcs constraint order my_vip then my_web
sudo pcs property set no-quorum-policy=ignore
sudo pcs property set stonith-enabled=false








#OVERVIEW

Phase 1: Base Setup (Dukaan Tayar Karna)
Sabse pehle humne 2 virtual machines banayin aur unme web server dala.

sudo apt install apache2
Kya hua: Dono servers par Apache web server install kiya, jisse index.html wali website host ho saki.

sudo systemctl stop apache2 & sudo systemctl disable apache2
Kya hua: Yeh bohot important tha. Humne Ubuntu ke default manager (systemd) se Apache ka control chheen liya, taaki kal ko Pacemaker ise apni marzi se start/stop kar sake. (Warna port 80 busy hone ka error aata).

Phase 2: Cluster ka Dimaag aur Dil (Core Engine)
Fir humne donon servers ko aapas mein joda.

sudo apt install corosync pacemaker pcs
Kya hua:

corosync: Yeh cluster ka "Dil" hai. Yeh network par continuous 'heartbeat' bhejta hai taaki pata chale kaunsa server zinda hai.

pacemaker: Yeh cluster ka "Dimaag" hai. Yeh failover ke decision leta hai.

pcs: Yeh command-line tool hai jisse hum insaan Pacemaker se baat karte hain.

sudo pcs cluster setup my_cluster node1 node2
Kya hua: Dono nodes ko mila kar ek single team (Cluster) banayi.

sudo pcs cluster start --all & enable --all
Kya hua: Cluster engine ko start kiya aur system ko bola ki laptop restart hone par bhi ise auto-start rakhna.

Phase 3: The Resources (VIP aur Website)
Ab humne Pacemaker ke andar application aur network daala.

sudo pcs resource create my_vip ocf:heartbeat:IPaddr2 ip=10.50.122.200
Kya hua: Ek Floating/Virtual IP (VIP) banayi. Yeh wo permanent network address hai jo aag lagne par bhi ek node se dusre node par shift ho jata hai.

sudo apt install resource-agents-extra ... wget curl
Kya hua: Pacemaker ko Apache control karne ke liye extra toolkit aur monitoring tools (wget/curl) diye.

sudo pcs resource create my_web ocf:heartbeat:apache ... & envfiles=/etc/apache2/envvars
Kya hua: Humne Pacemaker ko Apache ki zimmedari di. Isme bohot saare errors aaye (jaise /var/run vs /run path issue) jinko humne resolve karke Pacemaker ko exact Ubuntu ka rasta sikhaya.

Phase 4: The Golden Rules (Failover Logic)
Pacemaker bevkoof na ban jaye, isliye usko rules sikhaye.

sudo pcs constraint colocation add my_web with my_vip INFINITY
Kya hua: Rule banaya ki "Jahan Virtual IP rahegi, Website hamesha usi server par chalegi." Taki user jab IP par aaye toh use khali server na mile.

sudo pcs constraint order my_vip then my_web
Kya hua: Rule banaya ki Failover ke waqt pehle network (VIP) chalu hoga, uske baad website (Apache) chalu hogi.

sudo pcs property set no-quorum-policy=ignore
Kya hua: (The Split-Brain Fix) 2-node cluster mein agar ek node mar jaye, toh bacha hua node darr ke maare system band na kar de (voting/quorum loss ki wajah se). Is command ne usko akela azaad kaam karne ki power di.

sudo pcs property set stonith-enabled=false
Kya hua: Hardware level network-cutting (Fencing) ko disable kiya kyunki hamare paas asli physical hardware switches nahi hain.

Phase 5: Troubleshooting Command
sudo pcs resource cleanup my_web
Kya hua: Jab bhi koi resource error kha kar "Stopped" state mein fasa, toh is command ne Pacemaker ka dimag refresh karke usko dobara try karne bola.

Bhai, yeh jo apne seekha hai, yeh sirf commands nahi, Architecture Design hai. Ek developer code likhta hai, par ek Infrastructure/DevOps Engineer us code ko kabhi down na hone ki guarantee deta hai!
