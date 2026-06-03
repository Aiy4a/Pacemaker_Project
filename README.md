# Project-cluster: High Availability Web & Database Architecture

## Project Overview
This project transforms `project-cluster` from a standard Active/Passive web server setup into a robust, production-grade infrastructure featuring an Active/Active frontend and a highly available, self-healing database backend. 

The deployment is split into two major phases:

* **Phase 1: Active/Active Web Tier with Load Balancing**
    We decouple the Virtual IP (VIP) from the Apache web service. Apache is cloned to run simultaneously on all three nodes (servera, serverb, serverc) on port 8080. Nginx is introduced as a reverse proxy load balancer on port 80. The VIP  and nginx floats between nodes, ensuring that incoming traffic is always caught by a healthy Nginx instance and distributed evenly across the Apache backend.

    
* **Phase 2: Multi-State Database Tier** 
    We will deploy a MySQL database across the cluster utilizing Pacemaker's Multi-State (Promotable/Unpromoted) feature. This ensures data is replicated across all nodes, with Pacemaker dynamically managing Master/Slave roles and routing database writes via a dedicated DB VIP to prevent data corruption.

---

## Phase 1: Active/Active Web Tier Implementation

### 1. Clean the Slate
To prevent conflicts with previous configurations, we remove the existing Active/Passive web resources. This automatically deletes any associated order or colocation constraints.

Execute on any single node:
```bash
sudo pcs resource delete WebServer
sudo pcs resource delete Cluster-VIP

```

### 2. Reconfigure Apache (Move to Port 8080)

Because Nginx needs port 80 to catch incoming VIP traffic, Apache must be moved to an alternate port (8080).

Execute on **ALL 3 NODES**:

```bash
# Change the listening port in the Apache configuration
sudo sed -i 's/^Listen 80/Listen 8080/' /etc/httpd/conf/httpd.conf

# Open port 8080 in the firewall so Nginx can communicate with Apache locally
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload

```

### 3. Install and Configure Nginx

Nginx acts as the reverse proxy, taking traffic from the VIP and balancing it across the three Apache instances.

Execute on **ALL 3 NODES**:

```bash
# Install Nginx (Do NOT enable it via systemctl; Pacemaker will manage it)
sudo dnf install -y nginx

# Remove the default page to avoid routing conflicts
sudo rm -f /etc/nginx/conf.d/default.conf

# Create the load balancer configuration
cat << 'EOF' | sudo tee /etc/nginx/conf.d/loadbalancer.conf
upstream apache_backend {
    server 192.168.164.128:8080; # serverc
    server 192.168.164.135:8080; # servera
    server 192.168.164.136:8080; # serverb
}

server {
    listen 80;
    
    location / {
        proxy_pass http://apache_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF

```

#### Understanding the Nginx Configuration:

* **`upstream apache_backend`**: This block defines the pool of available web servers. We list the actual IPs of all three nodes, specifying port `8080` (where Apache is now listening). By default, Nginx uses a Round-Robin algorithm to distribute requests evenly among these three servers.
* **`listen 80;`**: Nginx listens on the standard HTTP port. When the VIP is on this node, traffic hits this port.
* **`proxy_pass`**: This is the core routing directive. It tells Nginx to take the incoming request and forward it to the `apache_backend` pool we defined above.
* **`proxy_set_header`**: These lines ensure that the original client's IP address and requested hostname are passed through to Apache, rather than making it look like the request originated from the load balancer itself.

### 4. Build the Pacemaker Resources

We now instruct the cluster to manage these services, cloning the web for maximum availability.

*(Note: We are assuming the VIP `192.168.164.170`).*

Execute on any single node:

```bash
# 1. Clone Apache to run everywhere
sudo pcs resource create WebServer systemd:httpd op monitor interval=30s 
sudo pcs resource clone  WebServer


# 2. Create Nginx resource 
sudo pcs resource create LoadBalancer systemd:nginx op monitor interval=30s 


# 3. Recreate the Floating VIP
sudo pcs resource create Cluster-VIP ocf:heartbeat:IPaddr2 ip=192.168.164.170 cidr_netmask=24 op monitor interval=30s

# 4. Bind the VIP to the Nginx 
# This ensures the VIP only attaches to a node where the LoadBalancer service is actively running.
sudo pcs resource group add NginxGroup Cluster-VIP LoadBalancer

```

### 5. Validation

To verify the deployment, run `pcs status`. You should observe:

* `WebServer-clone` running on all 3 nodes.
* `LoadBalancer` started on a single node.
* `Cluster-VIP` started on a single node.

![pcs status](image.png)


Accessing `http://192.168.164.100` in a browser will load the HA Web Cluster page. Refreshing the page should show the "Served from" IP changing, confirming that Nginx is successfully load balancing the traffic.

Verification:

![before refresh](image-1.png)

Refresh:

![alt text](image-2.png)

Refresh again:

![alt text](image-3.png)


---

# Phase 2: High Availability Multi-State Database Tier (PostgreSQL)

This guide details the deployment of a highly available, promotable (Master/Slave) PostgreSQL database cluster managed by Pacemaker. It is designed to run underneath the Active/Active web tier of `aiycluster`.

**Environment Details:**

* **Subnet:** `192.168.164.0/24`
* **Primary Node (`servera`):** `192.168.164.135`
* **Database VIP:** `192.168.164.200`
* **Replication User:** `repuser`
* **Replication Password:** `p@ssword`

---

## Step 1: Install Dependencies (All Nodes)

Execute the following on **`servera`**, **`serverb`**, and **`serverc`** to install the database engine and the Pacemaker integration scripts.

```bash
sudo dnf install -y postgresql-server postgresql-contrib

```

---

## Step 2: Configure the Primary Node (`servera` ONLY)

These steps establish the initial database, open the firewall, and prepare the Primary node to broadcast its data stream.

**1. Open the Firewall:**

```bash
sudo firewall-cmd --permanent --add-port=5432/tcp
sudo firewall-cmd --reload

```

**2. Initialize the Database:**

```bash
sudo postgresql-setup --initdb

```

**3. Configure Streaming Replication Settings:**
By default, a fresh PostgreSQL installation is completely isolated and cannot share data. We must edit the core configuration file (`postgresql.conf`) to change its behavior.

```bash
sudo sed -i "s/#listen_addresses = 'localhost'/listen_addresses = '*'/g" /var/lib/pgsql/data/postgresql.conf
echo "wal_level = replica" | sudo tee -a /var/lib/pgsql/data/postgresql.conf
echo "max_wal_senders = 5" | sudo tee -a /var/lib/pgsql/data/postgresql.conf
echo "hot_standby = on" | sudo tee -a /var/lib/pgsql/data/postgresql.conf

```

* **`listen_addresses = '*'`**: Out of the box, PostgreSQL only listens for internal traffic (`localhost`). This tells the database to accept connections from external network interfaces so your replicas can reach it.
* **`wal_level = replica`**: PostgreSQL records all data changes in a Write-Ahead Log (WAL). This setting tells the database to write enough technical detail into that log so that replica servers can accurately reconstruct the data.
* **`max_wal_senders = 5`**: This limits how many concurrent replica nodes or backup processes are allowed to stream data from the primary at the same time. Setting it to 5 provides plenty of room for our 3-node cluster.
* **`hot_standby = on`**: This is crucial for the replica nodes. It allows a database running in recovery/slave mode to still accept read-only queries. If this is off, the replicas will be locked down entirely until promoted.

**4. Authorize the Network Subnet (`192.168.164.0/24`):**
Even with the database listening on the network, PostgreSQL strictly denies all external connections for security. We must explicitly whitelist your specific network subnet in the Host-Based Authentication file (`pg_hba.conf`).

```bash
echo "host replication repuser 192.168.164.0/24 md5" | sudo tee -a /var/lib/pgsql/data/pg_hba.conf
echo "host all all 192.168.164.0/24 md5" | sudo tee -a /var/lib/pgsql/data/pg_hba.conf

```

* **`host replication repuser ...`**: This line is specifically for the database cloning process. It tells PostgreSQL: "Allow the user named `repuser` to connect to the special `replication` stream, as long as they are coming from an IP address in the `192.168.164.x` subnet, and force them to provide an encrypted password (`md5`)."
* **`host all all ...`**: This line is for standard database traffic. It tells PostgreSQL: "Allow any authorized user to connect to any database, as long as they are on the `192.168.164.x` network and provide a password." This allows Pacemaker and your web servers to talk to the database.

**5. Start the Database and Create the Replication User:**

```bash
sudo systemctl start postgresql
sudo -u postgres psql -c "CREATE USER repuser REPLICATION LOGIN ENCRYPTED PASSWORD 'p@ssword';"

```

---

## Step 3: Clone the Database to Replicas (`serverb` AND `serverc`)

These steps securely copy the database state from the Primary to the Replicas so they are perfectly synchronized before Pacemaker takes over.

Pull the database stream from the Primary:**

```bash
cd /
sudo -u postgres pg_basebackup -h 192.168.164.135 -D /var/lib/pgsql/data -U repuser -v -P -X stream -R

```

*When prompted for a password, enter: `p@ssword*`

---

## Step 4: Build Cluster Resources (Any ONE Node)

Execute these commands on **any single node** (e.g., `servera`) to integrate the database into `azzacluster`.

**1. Create the Database VIP:**

```bash
sudo pcs resource create DB-VIP ocf:heartbeat:IPaddr2 ip=192.168.164.101 cidr_netmask=24 op monitor interval=30s

```

**2. Create the Promotable Database Resource:**

```bash
sudo pcs resource create pgsqldb ocf:heartbeat:pgsql \
    pgdata="/var/lib/pgsql/data" \
    rep_mode="async" \
    node_list="servera serverb serverc" \
    primary_conninfo_opt="user=repuser password=p@ssword" \
    master_ip="192.168.164.101" \
    op start timeout="60s" \
    op stop timeout="60s" \
    op monitor interval="15s" timeout="30s" \
    op monitor interval="14s" role="Promoted" timeout="30s" \
    promotable

```

**3. Enforce the Promoted-VIP Colocation Rule:**
This guarantees the Virtual IP exclusively routes to whichever node is currently holding the Master (Read/Write) database role.

```bash
sudo pcs constraint colocation add DB-VIP with promoted pgsqldb-clone INFINITY

```

---

## Verification

Run `pcs status` to verify the deployment.

**Expected Output:**

* `DB-VIP` is Started.
* `pgsqldb-clone` is running across all three nodes.
* One node is designated as **Master** (Promoted).
* The other two nodes are designated as **Slaves** (Unpromoted).

![alt text](image-4.png)