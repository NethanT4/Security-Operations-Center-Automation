# Installation and Configuration of Cassandra, Elasticsearch, and TheHive

# 1. Cassandra Configuration (cassandra.yaml)
Cassandra is a distributed NoSQL database used by TheHive to store and manage data.
Step 1: Open the configuration file
sudo nano /etc/cassandra/cassandra.yaml

Step 2: Configure Cassandra
Make the following changes:

1. Cluster Name
   - Change the cluster name to mydfir.
   - This identifies the Cassandra cluster.
2. Listen Address
   - Ensure listen_address is configured correctly.
   - Specifies the IP address on which Cassandra listens for connections from other Cassandra nodes.
3. RPC Address
   - Configure rpc_address.
   - Specifies the address Cassandra uses for client connections.
4. Seed Provider
   - Configure the seed provider.
   - Seed nodes help other Cassandra nodes discover the cluster.

Step 3: Restart Cassandra
1. Stop Cassandra:
sudo systemctl stop cassandra
2. Remove old Cassandra files (as required by the installation procedure).
3. Start Cassandra again:
sudo systemctl start cassandra


Step 4: Check Cassandra Status
sudo systemctl status cassandra


# 2. Elasticsearch Configuration (elasticsearch.yml)
Elasticsearch is a search and analytics engine. TheHive uses it to index and search data efficiently.
Step 1: Open the configuration file
sudo nano /etc/elasticsearch/elasticsearch.yml


Step 2: Configure Elasticsearch
Make the following changes:
1. Cluster Name
   - Set the appropriate cluster name.
   - Identifies the Elasticsearch cluster.
2. Node Name
   - Configure the node name.
   - Identifies the individual Elasticsearch server within the cluster.
3. Network Host
   - Configure network.host.
   - Specifies the network interface or IP address Elasticsearch listens on.
4. HTTP Port
   - Configure http.port.
   - Defines the port used for HTTP communication.
   - Default port: 9200.
5. Initial Master Nodes
   - Configure cluster.initial_master_nodes.
   - Specifies which nodes are eligible to participate in the initial master election when forming a new cluster.

Step 3: Check Elasticsearch Status
sudo systemctl status elasticsearch

# 3. TheHive Configuration (application.conf)
TheHive is a Security Incident Response Platform (SIRP) used by security teams to manage security incidents, investigations, and threat intelligence.

Step 1: Configure TheHive
Open its configuration file (typically):
sudo nano /etc/thehive/application.conf


Step 2: Modify the configuration

1. User and Group Settings
   - Change the user and group settings for TheHive.
   - Ensures the application runs with the correct permissions.
2. Application Base URL
   - Configure application.baseUrl.
   - Defines the base URL used to access TheHive.
3. Cluster Name
   - Change the cluster name to mydfir.
   - Ensures the configuration matches the intended environment.

Step 3: Start TheHive
sudo systemctl start thehive

Step 4: Enable TheHive
sudo systemctl enable thehive
Enabling the service ensures that TheHive starts automatically when the system boots.

Step 5: Check TheHive Status
sudo systemctl status thehive

# To Open hive
1. Keep the Terminal 1 tab running 
   sudo -u cassandra /usr/sbin/cassandra -f open .

2. Make sure Elasticsearch (9200) and Cassandra (9042) are listening before running 
   sudo systemctl restart thehive.

3. Open http://localhost:9000.