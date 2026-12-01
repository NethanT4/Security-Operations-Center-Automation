1. Send Events (Windows 10 Client → Router → Internet): The Wazuh Agent on the Windows 10 endpoint captures local security/system events and sends them outbound through the network router toward the Wazuh Manager.

2. Receive Events (Internet → Wazuh Manager): The Wazuh Manager ingests the incoming events, parses/normalizes the log data, and evaluates them against detection rules to identify suspicious activity.

3. Send Alerts (Wazuh Manager → Shuffle): When rule conditions are met, Wazuh generates an alert and forwards it to Shuffle to kick off an automated playbook/workflow.

4. Enrich IOCs (Shuffle ↔ Internet / Threat Intel): Shuffle extracts indicators (such as suspicious IPs, domains, or file hashes) from the alert and queries external threat intelligence services over the internet to gather reputation and context.

5. Send Alerts (Shuffle → TheHive): Shuffle creates or updates an alert/case in TheHive with the alert details and enrichment findings so the investigation is tracked centrally.

6. Send Emails (Shuffle → Internet): Shuffle sends automated email notifications or summaries (for instance, high-severity alert digests or approval prompts) out via mail/internet services.

7. Send & Receive Email (Internet ↔ SOC Analyst): The SOC Analyst receives alert notifications and can reply or coordinate while reviewing full investigation details in TheHive.

8. Send Response Action & Perform Responsive Action (Shuffle / SOC Analyst → Wazuh Manager → Windows 10 Client): Once a threat is confirmed (either automatically by a Shuffle playbook or after analyst review/approval), a response action is sent through the Wazuh Manager (such as a Wazuh Active Response command) to execute containment—like blocking a connection or isolating the Windows 10 host.