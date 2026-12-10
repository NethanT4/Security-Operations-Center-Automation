Step 1: Install required dependencies#
Start by installing the necessary dependencies for TheHive.


DEB (Debian/Ubuntu)
RPM (RHEL/Fedora)
Run the following commands:


sudo apt update
sudo apt install wget curl gnupg coreutils apt-transport-https git ca-certificates ca-certificates-java software-properties-common python3-pip lsb-release unzip

Step 2: Set up the Java virtual machine (JVM)#
TheHive requires Java to run its application server and to manage various processes. TheHive 6.x runs on Java 17, while Apache Cassandra 4.0.x to 4.1.x requires Java 11 and doesn't support Java 17. On this standalone server, where both share the host, the two versions are installed side by side:

Java 11 stays the system default, used by Cassandra.
TheHive is pinned to Java 17 in its service file at Step 5.2.
Java support

For security and long-term support, use Amazon Corretto, which provides OpenJDK builds maintained by Amazon.
TheHive 6.x requires Java 17. Earlier Java versions are no longer supported for TheHive itself, but Java 11 remains required on the host for Cassandra 4.0.x to 4.1.x.
This dual-version setup applies to TheHive 6.x only: to install TheHive 5.x, Java 11 alone is required. Skip the Java 17 package here and the pin at Step 5.2.
Java security updates

TheHive packages don't include a Java runtime, and upgrading TheHive doesn't update Java. Apply the security updates of your Java vendor to Java 17 on each TheHive node, then restart TheHive.


DEB
RPM
Other installation methods
Run the following commands:


wget -qO- https://apt.corretto.aws/corretto.key | sudo gpg --dearmor -o /usr/share/keyrings/corretto.gpg
echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" | sudo tee -a /etc/apt/sources.list.d/corretto.sources.list
sudo apt update
sudo apt install java-common java-11-amazon-corretto-jdk java-17-amazon-corretto-jdk
echo JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto" | sudo tee -a /etc/environment
export JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto"
Verify the installation.


java -version
The system default must report version 11, the version Cassandra uses:


openjdk version "11.0.28" 2025-07-15
OpenJDK Runtime Environment Corretto-11.0.28.6.1 (build 11.0.28+6-LTS)
OpenJDK 64-Bit Server VM Corretto-11.0.28.6.1 (build 11.0.28+6-LTS, mixed mode)
If a different Java version appears, set Java 11 as the default using sudo update-alternatives --config java. Never set the system default to Java 17 on a host running Cassandra.

Verify that Java 17 is installed as well, at the path used to pin TheHive at Step 5.2:


/usr/lib/jvm/java-17-amazon-corretto/bin/java -version

 Step 3: Install and configure Apache Cassandra#
Apache Cassandra is a database system that's used in TheHive as the back-end database for storing and managing incident response data.

Single node configuration

In this guide, you will configure Cassandra as a single node on your server, which is fine for running TheHive. If you ever need multiple nodes later for higher performance, redundancy, or failover, refer to Set Up a Cluster with Packages for detailed instructions.

Cassandra supported versions

TheHive is fully compatible with Cassandra version 4.1.x.

Step 3.1: Install Cassandra#

DEB
RPM
Other installation methods
Add Cassandra repository references.

a. Download Cassandra repository keys.


wget -qO -  https://downloads.apache.org/cassandra/KEYS | sudo gpg --dearmor  -o /usr/share/keyrings/cassandra-archive.gpg
b. Check if the /etc/apt/sources.list.d/cassandra.sources.list file exists. If it doesn't, create it.

c. Add the repository to your system by appending the following line to the /etc/apt/sources.list.d/cassandra.sources.list file.


echo "deb [signed-by=/usr/share/keyrings/cassandra-archive.gpg] https://debian.cassandra.apache.org 41x main" |  sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
Update your package index and install Cassandra using the following commands:


sudo apt update
sudo apt install cassandra
Verify that Cassandra is installed.


sudo systemctl status cassandra
This will show you the status of the Cassandra service. If Cassandra is installed you should see details about the service. If it's not installed, you will receive an error indicating that the service isn't found.

By default, data is stored in /var/lib/cassandra. Set appropriate permissions for this directory to avoid any issues with data storage and access.


sudo chown -R cassandra:cassandra /var/lib/cassandra
Refer to the official Cassandra documentation website for the most up-to-date instructions.


Step 3.2: Configure JVM options for Cassandra#
Configuration folder on RPM-based distributions

On RPM-based distributions, Cassandra configuration files are in /etc/cassandra/conf/ instead of /etc/cassandra/. Adjust the paths in the following steps accordingly.

The Java virtual machine (JVM) is what runs Cassandra. The JVM options control how much memory Cassandra can use, how it manages that memory, and other performance-related settings. By default, Java determines heap size automatically, which isn't recommended for production environments and may cause memory contention or out-of-memory errors.

Check if the /etc/cassandra/jvm-server.options exists. If it doesn't, create it.

Open the /etc/cassandra/jvm-server.options file using a text editor.

In the jvm-server.options file, set the JVM options.

Heap size guidelines for Cassandra

Heap allocation must not exceed 50% of the available RAM and should not be less than 2 GB. Available RAM refers to the memory remaining after accounting for the operating system and other services running on the same host.


-Xms<heap_size>
-Xmx<heap_size>
-Xmn<young_gen_size>
Replace <heap_size> with the desired heap size and <young_gen_size> with the desired young generation size. Xms sets the initial heap size, Xmx sets the maximum, and Xmn sets the size of the young generation, where short-lived objects are allocated.

Recommended Cassandra values when all services share the same host


Without Cortex
With Cortex

16 GB RAM
32 GB RAM

-Xms2g
-Xmx4g
-Xmn200m


For recommended values across all services, see Tune JVM Memory.

Save your modifications in the jvm-server.options file.

Step 3.3: Configure Cassandra#
Configure Cassandra by modifying settings within the cassandra.yaml file.

Locate the cassandra.yaml file.

Open the cassandra.yaml file using a text editor.

In the cassandra.yaml file, set the cluster_name parameter to the desired name. This name will help identify your Cassandra cluster.

Replace Test Cluster with your new cluster name.

Optional: In the cassandra.yaml file, change the default directory path values for the data_file_directories, commitlog_directory, saved_caches_directory, and hints_directory parameters. These tell Cassandra where to store its data, commit logs, cached files, and hint files.

Parameter	Default directory path value
data_file_directories	/var/lib/cassandra/data
commitlog_directory	/var/lib/cassandra/commitlog
saved_caches_directory	/var/lib/cassandra/saved_caches
hints_directory	var/lib/cassandra/hints
Set the appropriate permissions on each directory path to ensure Cassandra can read and write data properly.


sudo chown -R cassandra:cassandra <directory_path>
Replace <directory_path> with the actual directory path. Do this for each directory listed in the previous step.

Recommended: In the cassandra.yaml file, enable authentication.

Set the following parameters with these exact values:


authenticator: PasswordAuthenticator
authorizer: CassandraAuthorizer 
Danger of no authentication

Running Cassandra without authentication is strongly discouraged—especially in production environments. Doing so exposes your database to unauthorized access and can compromise the security of your entire TheHive deployment.

Save your modifications in the cassandra.yaml file.

Example of a cassandra.yaml file configuration


# content from cassandra.yaml
[..]
cluster_name: 'thp'
data_file_directories:
- '/var/lib/cassandra/data'
commitlog_directory: '/var/lib/cassandra/commitlog'
saved_caches_directory: '/var/lib/cassandra/saved_caches'
hints_directory: '/var/lib/cassandra/hints'
authenticator: PasswordAuthenticator
authorizer: CassandraAuthorizer
[..]
Step 3.4: Start the Cassandra service#

DEB
RPM
Check whether the Cassandra service started automatically before configuring it.


sudo systemctl status cassandra
If it's running, stop it and remove existing data.


sudo systemctl stop cassandra
sudo rm -rf /var/lib/cassandra/*
Start the Cassandra service.


sudo systemctl start cassandra
Enable the Cassandra service to restart automatically after a system reboot.


sudo systemctl enable cassandra
Verify that Cassandra is running.


sudo systemctl status cassandra
If Cassandra is running, you should see an active status in green.


Default port for Cassandra communication

Cassandra defaults to listening on port 9042/tcp for client communication.

Troubleshooting Cassandra

Service won’t start → Check logs in /var/log/cassandra/. Look for binding or configuration errors in cassandra.yaml.
Port 9042 not reachable → Verify firewall rules and confirm Cassandra is listening with ss -tlnp | grep 9042.
Step 3.5: Set a secure password for authentication (if you enabled authentication in Step 3.3)#
Python compatibility for cqlsh

cqlsh requires Python 3.10 to 3.14. If your Linux distribution provides an older Python version by default, you must install a compatible version alongside it and explicitly use it to create the cqlsh virtual environment: /path/to/python3.12 -m venv "${VENV_PATH}".

By default, Cassandra uses the cassandra username and the password cassandra. For security reasons, especially in production environments, you must change this password immediately after setup.

To do this, you'll use CQL, the Cassandra Query Language, which is similar in purpose to SQL.

Install cqlsh.

Install cqlsh from PyPI in a Python virtual environment:


VENV_PATH=$HOME/.venv
sudo apt update
sudo apt install python3-venv
python3 -m venv "${VENV_PATH}"
"${VENV_PATH}/bin/pip" install cqlsh
On RPM-based distributions, skip the two apt commands. The venv module is included with Python.

Activate the virtual environment so that the cqlsh command runs from it, then verify the installation:


source "${VENV_PATH}/bin/activate"
cqlsh --version
Connect to Cassandra using default credentials.


cqlsh -u cassandra -p cassandra
If the connection is successful, you'll see output similar to:


Connected to xxx at xx.xx.xx.xx:xxxx
[cqlsh 6.2.0 | Cassandra 4.1.9 | CQL spec 3.4.6 | Native protocol v5]
Change the default password.


ALTER USER cassandra WITH PASSWORD '<authentication_cassandra_password>';
Replace <authentication_cassandra_password> with the password you intend to use for the cassandra superuser account.

Disconnect from the session.

Press Ctrl+D to exit the cqlsh shell.

Reconnect using your new password.


cqlsh -u cassandra
Step 3.6: Create a new administrator role (if you enabled authentication in Step 3.3)#
To avoid relying on the default cassandra superuser account, create a new administrator role and then deactivate or delete the default user.

Create the admin role.


CREATE ROLE admin WITH PASSWORD = '<authentication_admin_password>' AND LOGIN = true AND SUPERUSER = true;
Replace <authentication_admin_password> with the password you intend to use for the admin superuser account.

Disconnect from the session.

Press Ctrl+D to exit the cqlsh shell.

Reconnect as the new admin.


cqlsh -u admin
Deactivate the default cassandra user.


ALTER ROLE cassandra WITH SUPERUSER = false AND LOGIN = false;
If your security policy requires deleting default accounts, delete the role instead:


DROP ROLE cassandra;
Step 3.7: Create the keyspace and a role for TheHive (if you enabled authentication in Step 3.3)#
Create the thehive keyspace with basic replication.

A keyspace is the Cassandra equivalent of a database. The replication factor defines how many copies of the data are stored across the cluster.


CREATE KEYSPACE thehive
WITH replication = {
'class': 'SimpleStrategy',
'replication_factor': 1
};
Verify that the keyspace exists.


DESCRIBE KEYSPACES;
Create a dedicated role for TheHive.


CREATE ROLE thehive WITH LOGIN = true AND PASSWORD = '<thehive_role_password>';
Replace <thehive_role_password> with the password you intend to use for the thehive role.

Note this password

Keep this password secure. You'll need to enter it in TheHive configuration file at Step 5.2 so the application can connect to the Cassandra database.

Grant access to the keyspace.


GRANT ALL PERMISSIONS ON KEYSPACE thehive TO 'thehive';
 Step 4: Install and configure Elasticsearch#
Elasticsearch is a data indexing and search engine that's used in TheHive to manage data indices. Starting with version 5.5, it can also replace Apache Cassandra (JanusGraph) for storing audit logs.

Single node configuration

In this guide, you will configure Elasticsearch as a single node on your server, which is fine for running TheHive. If you ever need multiple nodes later for higher performance, redundancy, or failover, refer to Set Up a Cluster with Packages for detailed instructions.

Elasticsearch supported versions

TheHive

TheHive version	Elasticsearch
5.5.10 - 6.0.0	7.11.x - 9.5.x
5.5.0 - 5.5.9	7.11.x - 8.x
5.3.0 - 5.4.11	7.10.x - 8.x
5.0.0 - 5.2.16	7.2.x - 7.17.x
If using Elasticsearch for audit log storage, you must use Elasticsearch 7.17 or later.

Cortex

Cortex version	Elasticsearch
4.x	8.x
3.2.1 and earlier	7.x
Sharing a single Elasticsearch instance between TheHive and Cortex isn't recommended. If you must do it, ensure the Elasticsearch version is compatible with both applications.

OpenSearch support

Starting with version 5.3, TheHive supports OpenSearch for advanced use cases, except for audit log storage.

Step 4.1: Install Elasticsearch#

DEB
RPM
Other installation methods
Add Elasticsearch repository references.

a. Download Elasticsearch repository keys.


wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch |  sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
sudo apt-get install apt-transport-https
b. Check if the /etc/apt/sources.list.d/elastic-9.x.list file exists. If it doesn't, create it.

c. Add the repository to your system by appending the following line to the /etc/apt/sources.list.d/elastic-9.x.list file.


echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" |  sudo tee /etc/apt/sources.list.d/elastic-9.x.list 
Update your package index and install Elasticsearch using the following commands:


sudo apt update
sudo apt install elasticsearch=<version>
Replace <version> with an Elasticsearch version that TheHive supports, for example 9.5.5. See the supported versions.

Hold the package so that system upgrades don't move Elasticsearch to an unsupported version.


sudo apt-mark hold elasticsearch
Refer to the official Elasticsearch documentation website for the most up-to-date instructions.


Step 4.2: Configure Elasticsearch#
Configure the /etc/elasticsearch/elasticsearch.yml file#
Open the /etc/elasticsearch/elasticsearch.yml file using a text editor.

In the elasticsearch.yml file, set the cluster.name parameter to the desired name. This name will help identify your Elasticsearch cluster.

Replace my-application with your new cluster name.

Default commented line

This line is commented out by default. Uncomment it to ensure your new value is applied.

In the elasticsearch.yml file, set the thread_pool.search.queue_size to the desired number. This parameter controls how many search requests Elasticsearch can queue at the same time. If the queue is full, new requests will wait or be rejected.

Add the following line (or edit it if it already exists):


thread_pool.search.queue_size: <requests_limit>
Replace <requests_limit> with the number of requests you want to allow in the queue. For example, you can use 100000 for a single-node setup.

Optional: In the elasticsearch.yml file, change the default directory path values for the path.data and path.logs parameters. That tells Elasticsearch where to store its data and logs.

Parameter	Default directory path value
path.data	/var/lib/elasticsearch
path.logs	/var/log/elasticsearch
Recommended: Activate X-Pack security. It controls authentication, encryption, and other security features in Elasticsearch.

In the elasticsearch.yml file, add the desired security parameters from the official Elasticsearch security settings documentation.

At minimum add the following line (or edit it if it already exists):


xpack.security.enabled: true
Deactivating X-Pack security

You can deactivate X-Pack security by setting xpack.security.enabled: false, but this is strongly discouraged—especially in production environments. Doing so leaves your Elasticsearch instance unprotected against unauthorized access and compromises the security of your entire TheHive deployment.

Optional: In the elasticsearch.yml file, set the script.allowed_types parameter. This controls what types of scripts Elasticsearch is allowed to run for calculations, aggregations, or custom logic on your data.

By default, Elasticsearch allows both inline and stored scripts. For a standard single-node setup, you usually don’t need to change this.

You can restrict this if you want to allow only one type—or none by adding the following line (or edit it if it already exists):


script.allowed_types: <allowed_type>
Replace <allowed_type> with the type you want to allow: inline, stored, or none.

Save your modifications in the elasticsearch.yml file.

Example of a elasticsearch.yml file configuration


# content from /etc/elasticsearch/elasticsearch.yml
[..]
cluster.name: hive
thread_pool.search.queue_size: 100000
path.logs: "/var/log/elasticsearch"
path.data: "/var/lib/elasticsearch"
xpack.security.enabled: true
[..]
Configure JVM options for Elasticsearch#
The Java virtual machine (JVM) is what runs Elasticsearch. The JVM options control how much memory Elasticsearch can use, how it manages that memory, and other performance-related settings. By default, Java determines heap size automatically, which isn't recommended for production environments and may cause memory contention or out-of-memory errors.

Check if the /etc/elasticsearch/jvm.options.d/jvm.options exists. If it doesn't, create it.

Open the /etc/elasticsearch/jvm.options.d/jvm.options file using a text editor.

In the jvm.options file, set the JVM options.

Heap size guidelines for Elasticsearch

Heap allocation must not exceed 50% of the available RAM. Available RAM refers to the memory remaining after accounting for the operating system and other services running on the same host.


-Dlog4j2.formatMsgNoLookups=true
-Xms<heap_size>
-Xmx<heap_size>
Replace <heap_size> with the desired heap size. Xms sets the initial heap size, and Xmx the maximum heap size.

Set initial and maximum heap to the same value

Set -Xms and -Xmx to the same value to prevent heap resizing at runtime and reduce CPU overhead.

Deactivate memory swapping

Memory swapping on the host running Elasticsearch degrades performance: garbage collection and cluster communication then depend on disk speed instead of RAM. Deactivate swap entirely, or set bootstrap.memory_lock: true in elasticsearch.yml to lock the JVM heap in RAM. See Disable swapping in the official Elasticsearch documentation.

Recommended Elasticsearch values when all services share the same host


Without Cortex
With Cortex

16 GB RAM
32 GB RAM

-Xms3000m
-Xmx3000m


For recommended values across all services, see Tune JVM Memory.

Save your modifications in the jvm.options file.

Index creation and management in TheHive

Index creation occurs during TheHive initial startup, which may take some time to complete.
Similar to data and files, include indexes in the backup policy to ensure their preservation.
Remove and re-create indexes as needed.
Step 4.3: Start the Elasticsearch service#

DEB
RPM
Check whether the Elasticsearch service started automatically before configuring it.


sudo systemctl status elasticsearch
If it's running, stop it and remove existing data.


sudo systemctl stop elasticsearch
sudo rm -rf /var/lib/elasticsearch/*
Start the Elasticsearch service.


sudo systemctl start elasticsearch
Enable the Elasticsearch service to restart automatically after a system reboot.


sudo systemctl enable elasticsearch
Verify that Elasticsearch is running.


sudo systemctl status elasticsearch
If Elasticsearch is running, you should see an active status in green.


Troubleshooting Elasticsearch

Service not starting → Check /var/log/elasticsearch/ for JVM errors or heap misconfiguration.
Memory issues → Ensure heap (Xms/Xmx) is no more than 50% of system RAM.
Step 4.4: Set a user with the right permissions for TheHive (if you enabled X-Pack security in Step 4.2)#
The Elasticsearch DEB and RPM packages turn on TLS for the HTTP layer at installation, so the Elasticsearch API answers over HTTPS only. The curl commands below pass the certificate authority (CA) certificate generated at installation with --cacert.

Create a thehive user.


sudo /usr/share/elasticsearch/bin/elasticsearch-users useradd thehive -p <thehive_user_password> -r superuser
Replace <thehive_user_password> with a secure password you choose for your TheHive user.

Note this password

Keep this password secure. You'll need to enter it in TheHive configuration file at Step 5.2 so the application can connect to Elasticsearch.

Optional: Set a password for the elastic user. Skip this step if the password is already set.


sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic
For more details, refer to the official Elasticsearch documentation for the reset password tool.

Create or update a role with the privileges needed for TheHive.

Elasticsearch permission requirements

The thehive role needs the manage cluster privilege and the all indices privilege on thehive* indices:

A cluster health check at every startup requires the monitor cluster privilege, already covered by manage.
Stored script management via /_scripts/<index>-add and /_scripts/<index>-del at every startup requires manage. Elasticsearch provides no narrower privilege for this operation.
Index creation, updates, and occasional removal and re-creation of thehive* indices require the all indices privilege.
If you're using an existing Elasticsearch instance, confirm it can grant these privileges before connecting it to TheHive.

Create a role:


sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic:<elastic_user_password> -X POST "https://localhost:9200/_security/role/thehive_role" -H "Content-Type: application/json" -d '
{
  "cluster": ["manage"],
  "indices": [
    {
      "names": ["thehive*"],
      "privileges": ["all"]
    }
  ]
}'
Replace <elastic_user_password> with the password you set for the elastic user.

If successful, the command should return: {"role":{"created":true}}.

For more details, refer to the official Elasticsearch API documentation for role creation.

Update a role:


sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic:<elastic_user_password> -X PUT "https://localhost:9200/_security/role/<role>" -H "Content-Type: application/json" -d '
{
  "cluster": ["manage"],
  "indices": [
    {
      "names": ["thehive*"],
      "privileges": ["all"]
    }
  ]
}'
Replace <role> with the actual role name you want to update.

Replace <elastic_user_password> with the password you set for the elastic user.

For more details, refer to the official Elasticsearch API documentation for updating roles.

Assign the role to the user you'll use for TheHive.


sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic:<elastic_user_password> -X PUT "https://localhost:9200/_security/user/thehive" \
-H "Content-Type: application/json" \
-d '{
    "password" : "<thehive_user_password>",
    "roles" : ["thehive_role"]
}'
Replace <thehive_user_password> with the password you set for the thehive user.

Replace <elastic_user_password> with the password you set for the elastic user.

Replace thehive_role with actual role name if different.

If successful, the command should return: {"created":true}.

For more details, refer to the official Elasticsearch API documentation for updating users.

 Step 5: Install and configure TheHive#
Step 5.1: Install TheHive#
TheHive packages are distributed as RPM and DEB files, as well as ZIP binary packages, all available for direct download via tools like wget or curl, with installation performed manually.

All packages are hosted on an HTTPS-secured website and come with a SHA256 checksum and a GPG signature for verification.


DEB
RPM
ZIP binary packages
Destination path

The commands below use /tmp/ as the download path. Replace it with the full local directory path where you want to save the files.

Download the installation package along with its SHA256 checksum and signature files.

Using wget:


wget -O /tmp/thehive_6.0.0-3_all.deb https://thehive.download.strangebee.com/6.0/deb/thehive_6.0.0-3_all.deb
wget -O /tmp/thehive_6.0.0-3_all.deb.sha256 https://thehive.download.strangebee.com/6.0/sha256/thehive_6.0.0-3_all.deb.sha256
wget -O /tmp/thehive_6.0.0-3_all.deb.asc https://thehive.download.strangebee.com/6.0/asc/thehive_6.0.0-3_all.deb.asc
To download a specific version instead of the latest, use the following format:


wget -O /tmp/<file_name>.deb https://thehive.download.strangebee.com/<major.minor_version>/deb/<file_name>.deb
wget -O /tmp/<file_name>.deb.sha256 https://thehive.download.strangebee.com/<major.minor_version>/sha256/<file_name>.deb.sha256
wget -O /tmp/<file_name>.deb.asc https://thehive.download.strangebee.com/<major.minor_version>/asc/<file_name>.deb.asc
Replace <file_name> with the full name of the versioned file you want to install. For example, use thehive_5.8.2-1_all.
Replace <major.minor_version> with the corresponding version directory. For example, use 5.8.
Package repository

For details on package organization and naming conventions, see TheHive Package Repository.

Using curl:


curl -o /tmp/thehive_6.0.0-3_all.deb https://thehive.download.strangebee.com/6.0/deb/thehive_6.0.0-3_all.deb
curl -o /tmp/thehive_6.0.0-3_all.deb.sha256 https://thehive.download.strangebee.com/6.0/sha256/thehive_6.0.0-3_all.deb.sha256
curl -o /tmp/thehive_6.0.0-3_all.deb.asc https://thehive.download.strangebee.com/6.0/asc/thehive_6.0.0-3_all.deb.asc
To download a specific version instead of the latest, use the following format:


curl -o /tmp/<file_name>.deb https://thehive.download.strangebee.com/<major.minor_version>/deb/<file_name>.deb
curl -o /tmp/<file_name>.deb.sha256 https://thehive.download.strangebee.com/<major.minor_version>/sha256/<file_name>.deb.sha256
curl -o /tmp/<file_name>.deb.asc https://thehive.download.strangebee.com/<major.minor_version>/asc/<file_name>.deb.asc
Replace <file_name> with the full name of the versioned file you want to install. For example, use thehive_5.8.2-1_all.
Replace <major.minor_version> with the corresponding version directory. For example, use 5.8.
Package repository

For details on package organization and naming conventions, see TheHive Package Repository.

Verify the integrity of the downloaded package.

Check the SHA256 checksum by comparing it with the provided value.

a. Generate the SHA256 checksum of your downloaded package.


sha256sum /tmp/thehive_6.0.0-3_all.deb
b. Compare the output hash with the official SHA256 value listed in the .sha256 file.


cat /tmp/thehive_6.0.0-3_all.deb.sha256
c. If both hashes match exactly, the file integrity is verified. If not, the file may be corrupted or tampered with—don't proceed with installation, and contact the StrangeBee Security team.

Verify the GPG signature using the public key.

a. Download the public key at keys.download.strangebee.com using wget or curl.


wget -O /tmp/strangebee.gpg https://keys.download.strangebee.com/latest/gpg/strangebee.gpg

curl -o /tmp/strangebee.gpg https://keys.download.strangebee.com/latest/gpg/strangebee.gpg
b. Import the key into your GPG keyring.


gpg --import /tmp/strangebee.gpg
c. Verify the downloaded package signature.


gpg --verify /tmp/thehive_6.0.0-3_all.deb.asc /tmp/thehive_6.0.0-3_all.deb
d. Expected result.

You should see output similar to:


gpg: Good signature from "TheHive Project (TheHive release key) <support@thehive-project.org>"
The key fingerprint must match: 0CD5 AC59 DE5C 5A8E 0EE1 3849 3D99 BB18 562C BC1C

Expected GPG warning


gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
This warning is expected. It means the package is signed with the official TheHive release key, but you haven't marked this key as trusted in your local GPG setup. As long as you see Good signature and the fingerprint matches, the verification is successful. Don't mark our key as globally trusted—the warning is a normal safety reminder and should remain visible.
If you don't see Good signature, if the fingerprint differs, or if the signature is reported as BAD, don't install the package. This indicates the integrity or authenticity of the file can't be confirmed. Report the issue to the StrangeBee Security team.

Install the package.

Using apt-get to manage dependencies automatically:


sudo apt-get install /tmp/thehive_6.0.0-3_all.deb
Using dpkg:


sudo dpkg -i /tmp/thehive_6.0.0-3_all.deb

Step 5.2: Configure TheHive#
Standalone server configuration

In this guide, you will configure TheHive for a standalone server, with all components hosted on a single server. This setup is suitable for testing and production environments. For cluster deployments, refer to Set Up a Cluster with Packages.

Configure service#
Open the /etc/thehive/application.conf file using a text editor.

In the application.conf file, configure the service.

To ensure TheHive works correctly—especially with authentication mechanisms such as SSO—configure the application.baseUrl and play.http.context parameters. If required, you can also adjust http.address and http.port.

Default configuration:


[..]
# Service configuration
application.baseUrl = "http://localhost:9000"
play.http.context = "/"
[..]
application.baseUrl#
Replace http://localhost:9000 with the actual public URL that users will use to access TheHive.

Mandatory elements#
Protocol: Either http or https, depending on whether you configured HTTPS with a reverse proxy.
Host name: The DNS name or IP address that users enter in their browser.
Optional elements#
Port: The network port where TheHive is exposed. Include a port only when the public URL uses a non-standard port. Standard ports are 80 for HTTP and 443 for HTTPS.
Path segments: Needed if TheHive runs behind a reverse proxy under a subpath.
Listen address and port

By default, TheHive listens on all network interfaces (0.0.0.0) at port 9000.
These settings control how TheHive listens internally on the host and are independent of the public URL defined in application.baseUrl.

Use http.address and http.port to control how the service listens on the host.
Use application.baseUrl to define the public URL that TheHive communicates to clients.
To customize the listen address and port, see Update TheHive Service Configuration.

play.http.context#
If TheHive is served under a subpath when running behind a reverse proxy, set play.http.context to the matching path segment.

For configuration details, see Update TheHive Service Configuration.

For additional guidance on proxy usage, see Configure HTTPS for TheHive With a Reverse Proxy.

Service configuration examples

Root domain:

Without explicit port:


application.baseUrl = "https://thehive.example.org"
play.http.context = "/"
With explicit port:


application.baseUrl = "https://thehive.example.org:9000"
play.http.context = "/"
Custom path behind a reverse proxy:

Without explicit port:


application.baseUrl = "https://example.org/thehive"
play.http.context = "/thehive"
With explicit port:


application.baseUrl = "https://example.org:9000/thehive"
play.http.context = "/thehive"
Optional: Configure the secret key for the Play Framework.

TheHive uses a secret key to sign session cookies and ensure secure user authentication.

Skip this step if you installed TheHive using DEB or RPM packages—they generate the key automatically.

a. For other installation methods, generate and configure a secret key.


cat > /etc/thehive/secret.conf << _EOF_
play.http.secret.key="$(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 64 | head -n 1)"
_EOF_
Minimum key length

TheHive 5.4 and later requires a minimum 32-character secret key. The command above generates a 64-character key for enhanced security.

b. Set appropriate file permissions.


sudo chmod 400 /etc/thehive/secret.conf
sudo chown thehive:thehive /etc/thehive/secret.conf
Security requirements

Never share or commit your secret key to version control. Use different keys for each environment (development, staging, production).

In the application.conf file, configure the database and index.

Example of database and index configuration with authentication


# Content from /etc/thehive/application.conf
[..]
# Database and index configuration
db.janusgraph {
    storage {
        backend = cql
        hostname = ["127.0.0.1"]
        # Cassandra authentication (recommended)
        username = "thehive"
        password = "<thehive_role_password>"
        cql {
            keyspace = thehive
        }
    }
    index.search {
        backend = elasticsearch
        hostname = ["127.0.0.1"]
        index-name = thehive
        # Elasticsearch authentication (recommended)
        elasticsearch {
            http {
                auth {
                    type = basic
                    basic {
                        username = "thehive"
                        password = "<thehive_user_password>"
                    }
                }
            }
        }
    }
}
[..]
Replace <thehive_role_password> with the password set in Step 3.7.

Replace <thehive_user_password> with the password set in Step 4.4.

You can remove the lines under # Cassandra authentication (recommended) and # Elasticsearch authentication (recommended) if you didn’t enable authentication for Cassandra or Elasticsearch.

To set up SSL for Cassandra and Elasticsearch connections, see Configure Database and Index SSL.

HTTPS connection to Elasticsearch

Elasticsearch accepts HTTPS connections only, with certificates signed by the CA generated at installation. Configure TheHive to trust the /etc/elasticsearch/certs/http_ca.crt file by following Configure SSL for Elasticsearch. Without this configuration, TheHive can't connect to Elasticsearch.

Save your modifications in the application.conf file.

Configure JVM options for TheHive#
The Java virtual machine (JVM) is what runs TheHive. TheHive 6.x requires Java 17, so the service file first pins TheHive to the Java 17 runtime installed at Step 2. The JVM options then control how much memory TheHive can use, how it manages that memory, and other performance-related settings. By default, Java determines heap size automatically, which isn't recommended for production environments and may cause memory contention or out-of-memory errors.

Open the /etc/default/thehive file using a text editor.

Pin TheHive to Java 17 by adding the following line. This setting applies to TheHive service only: Cassandra keeps using the system default Java 11. Skip this line when installing TheHive 5.x, which runs on the system default Java 11.


JAVA_HOME="/usr/lib/jvm/java-17-amazon-corretto"
Uncomment the JAVA_OPTS variable.

In the thehive file, set the JVM options.

Heap size guidelines for TheHive

Heap allocation must not exceed 60% of the available RAM. Available RAM refers to the memory remaining after accounting for the operating system and other services running on the same host.


-Xms<heap_size>
-Xmx<heap_size>
-XX:MaxMetaspaceSize=<metaspace_size>
-XX:ReservedCodeCacheSize=<code_cache_size>
Replace <heap_size> with the desired heap size.

Set initial and maximum heap to the same value

Set -Xms and -Xmx to the same value to prevent heap resizing at runtime and reduce CPU overhead.

Replace <metaspace_size> with the desired Metaspace limit.

Replace <code_cache_size> with the desired code cache limit.

Recommended TheHive values when all services share the same host


Without Cortex
With Cortex

16 GB RAM
32 GB RAM

-Xms3000m
-Xmx3000m
-XX:MaxMetaspaceSize=400m
-XX:ReservedCodeCacheSize=400m


For recommended values across all services, see Tune JVM Memory.

Save your modifications in the thehive file.

(Optional) Step 5.3: 
5.5
 Configure audit log storage#
By default, TheHive stores audit logs in Apache Cassandra via JanusGraph. However, if your organization generates a large volume of audit logs, you can switch to Elasticsearch.

Elasticsearch offers better performance, reduced latency, and advanced search capabilities.

Audit logs visibility

With Elasticsearch, audit logs retain the visibility they had at the time of creation, regardless of the current visibility of the case. This means that even if you set restricted visibility for a case, audit logs remain visible to all users who originally had access.
With the default configuration using Apache Cassandra (JanusGraph), audit logs immediately become private if the visibility of the associated case is restricted. This means that even if audit logs were originally public, they will be hidden from all users once the case visibility is restricted.
Backups required

Regularly back up your Elasticsearch indices to ensure you can recover audit logs in the event of an incident. This is critical for maintaining the integrity and availability of your data.

Activate audit log storage#
Open the /etc/thehive/application.conf file.

In the application.conf file, activate audit log storage in Elasticsearch by adding the following lines:


audit {
  storage = elasticsearch
}
Save your modifications in the application.conf file.

Optional: Configure index template and Index Lifecycle Management (ILM)#
Adjust the application.conf file to configure the index template and Index Lifecycle Management (ILM) policy for the thehive-audits index. These settings control how Elasticsearch stores, rolls over, and deletes audit logs.

Supported configuration keys:

index-name: Name of the Elasticsearch index for audit logs (default: thehive-audits)
health-request-timeout: Timeout for checking cluster health
create.ext.number_of_replicas: Number of index replicas
create.ext.number_of_shards: Number of index shards
request-timeout: Timeout for Elasticsearch requests
hot.rollover.maxAge: Maximum age of an index before rollover
hot.rollover.maxSize: Maximum size of an index before rollover
delete.minAge: Minimum age before an index is deleted
Example

To create a new index every day or when it reaches 1 GB, and retain it for 7 days, use the following configuration:


audit {
    storage = elasticsearch
    elasticsearch {
        hot.rollover {
            maxAge = 1d
            maxSize = 1g
        }
        delete.minAge = 7d
    }
}
Index name conflict

The index name shouldn't be the same as the one used in JanusGraph. If you don’t configure a specific name, TheHive uses the JanusGraph index name appended with the suffix -audits.

Based on the configuration above, TheHive automatically generates the index template and ILM policy when it first writes audit data to Elasticsearch.

Index template#
Default generated index template:


{
  "index": {
    "lifecycle": {
      "name": "thehive-audits"
    },
    "number_of_shards": "1",
    "number_of_replicas": "1"
  }
}
ILM#
Default generated ILM:


{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "set_priority": {
            "priority": 100
          }
        }
      }
    }
  }
}
ILM generated from the example configuration

Based on the example configuration, TheHive will generate the following ILM policy:


{
  "policy": {
      "phases": {
          "hot": {
              "min_age": "0ms",
              "actions": {
                  "set_priority": {
                      "priority": 100
                  },
                  "rollover": {
                      "max_primary_shard_size": "1gb",
                      "max_age": "1d"
                  }
              }
          },
          "delete": {
              "min_age": "7d",
              "actions": {
                  "delete": {
                      "delete_searchable_snapshot": true
                  }
              }
          }
      }
  }
}
API calls changes

After migrating to Elasticsearch, the following Query API calls no longer work with audit logs stored in Elasticsearch:

listAudit
listAuditFromObject
getAudit
Instead, use the following API endpoints:

/api/v1/audit/list
/api/v1/audit/count
/api/v1/audit/$ID
These API calls are currently available but not yet officially documented and may change in future releases.

Step 5.4: Create the file storage directory#
Standalone server configuration

In this guide, you will configure local file storage for TheHive running on a standalone server, with all components hosted on the same server. This setup is suitable for testing and production environments. For cluster deployments, refer to Set Up a Cluster with Packages.

File storage contains attachments from cases, alerts, and organizations, as well as observables of type file. All files are stored in their original form as plaintext.

On a standalone server, these files are stored on the local filesystem. By default, TheHive uses /opt/thp/thehive/files as the storage path.

Create the storage directory.


sudo mkdir -p /opt/thp/thehive/files
Set ownership and permissions so that only the thehive user can read and write files.


sudo chown -R thehive:thehive /opt/thp/thehive/files
sudo chmod 700 /opt/thp/thehive/files
Storage location

You can change this default location by updating the localfs.location parameter in the application.conf file.

Step 5.5: Configure Cortex and MISP integration#
Cortex support

5.5
 Cortex 3.1.5 and earlier are no longer supported since version 5.5.

By default, TheHive enables both the Cortex and the Malware Information Sharing Platform MISP integration modules.

When you connect TheHive to Cortex, you can use analyzers to look up extra information about observables and get clear reports with the results. You can also use responders to take automatic actions on cases, alerts, or tasks to help with investigations and incident response.

When you connect TheHive to MISP, you can bring in threat intelligence by importing MISP events as alerts or cases to support your investigations. You can also share your findings back to MISP by exporting observables marked as indicators of compromise (IOCs) so other teams and communities can benefit.

If you don't plan to use either of these services, you can deactivate the corresponding module by uncommenting the related configuration line in the application.conf file.

To deactivate the Cortex module:


scalligraph.disabledModules += org.thp.thehive.connector.cortex.CortexModule
To deactivate the MISP module:


scalligraph.disabledModules += org.thp.thehive.connector.misp.MispModule
Step 5.6: Start TheHive service#
Start TheHive service and enable it at boot.


sudo systemctl start thehive
sudo systemctl enable thehive
Verify that TheHive is running.


sudo systemctl status thehive
If TheHive is running, you should see an active status in green.

Service startup delay

Be aware that the service may take some time to start initially.

To check that TheHive has finished starting, use one of the following methods:

Look for the Listening for HTTP line in TheHive log file:


sudo grep "Listening for HTTP" /var/log/thehive/application.log
TheHive is ready when the command returns a line such as [INFO] from play.core.server.PekkoHttpServer in main [] Listening for HTTP on /0.0.0.0:9000.

Request the public status endpoint, which doesn't require authentication:


curl http://localhost:9000/api/v1/status/public
TheHive is ready when the response contains its version.

Troubleshooting TheHive

If you run into issues, see Enable Trace Logging for Troubleshooting for guidance.

Open your web browser and go to the URL you configured in the application.baseUrl setting inside the /etc/thehive/application.conf file.

Port and path segment

If you configured application.baseUrl with an explicit port or a path segment, be sure to include them in the URL.

Perform the initial setup of the application by following the instructions in Perform Initial Login and Setup as an Admin.