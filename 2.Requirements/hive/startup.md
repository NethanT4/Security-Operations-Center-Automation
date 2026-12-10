terminal
wsl
1
Start Cassandra in Terminal 1 and keep it open
Open your WSL terminal and start Cassandra directly so port 9042 stays listening:

Bash
sudo -u cassandra /usr/sbin/cassandra -f
Verification: The log shows QueryProcessor.java:701 - Fully upgraded (or similar startup completion) and port 9042 is listening.

2
Verify Elasticsearch and start TheHive in Terminal 2
Open a second WSL terminal window/tab and run:

Bash
sudo systemctl status elasticsearch --no-pager
sudo systemctl restart thehive
sleep 20
Verification: elasticsearch is active/running, and systemctl restart thehive completes without error.

3
Confirm TheHive is ready and open the web UI
Run:

Bash
curl -m 5 -i http://localhost:9000/api/v1/status/public
Verification: The command returns HTTP/1.1 200 OK with "mitreCatalog":"Complete" in the JSON response, and http://localhost:9000 opens in your browser.