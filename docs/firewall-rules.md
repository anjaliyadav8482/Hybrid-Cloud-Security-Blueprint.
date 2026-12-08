Firewall Rules and Security Policies

1. Introduction

Firewalls are an important part of the Hybrid Cloud Security Blueprint. They monitor and control incoming and outgoing network traffic between the Internet, DMZ, internal network, and Cloud VPC.

The proposed architecture uses Next-Generation Firewalls (NGFW), internal segmentation firewalls, and cloud security controls to protect sensitive resources from unauthorized access and cyber threats.

2. Firewall Deployment

The following firewall controls are used:

1. Perimeter Firewall: Protects the network from external threats and filters traffic entering from the Internet.
2. Internal Firewall: Separates the DMZ from the internal network and controls communication between network segments.
3. Cloud Firewall: Protects cloud resources and controls traffic entering and leaving the Cloud VPC.
4. Security Groups: Control traffic to and from individual cloud resources, such as application servers and databases.
5. Network ACLs: Apply subnet-level traffic filtering within the Cloud VPC.

3. Firewall Rules Table

No.| Source| Destination| Service / Port| Action
1| Internet| Public WAF / Reverse Proxy| HTTPS (443)| Allow
2| Internet| Secure Email Gateway| SMTP (25)| Allow
3| Internet| Internal Network| All| Deny
4| Internet| Cloud Database| All| Deny
5| DMZ WAF| Internal Application Servers| HTTPS (443)| Allow
6| Secure Email Gateway| Approved Internal Mail Server| SMTP (25)| Allow
7| Employee Network| Internal Application Servers| HTTPS (443)| Allow
8| Application Servers| Database Servers| Approved Database Port| Allow
9| Authorized Administrators| Management Systems| Approved SSH/RDP Access| Allow
10| Unauthorized Sources| Protected Network Resources| All| Deny
11| On-Premises Network| Cloud VPN Gateway| IPsec VPN (UDP 500/4500)| Allow
12| Cloud Application Subnet| Cloud Database Subnet| Approved Database Port| Allow
13| Internet| Cloud Application and Database Subnets| Direct Access| Deny

Note: Rules must be configured according to the actual services used. The approved database port depends on the database technology. IPsec may also use ESP protocol 50 when NAT traversal is not used.

4. Stateful Inspection

Stateful inspection is a firewall technology that monitors active network connections.

It maintains information about established connections and allows valid response traffic for permitted sessions.

Example:

- An employee sends a request to an authorized application server.
- The firewall checks and permits the request.
- The application server sends a response.
- The firewall recognizes the established connection and allows the response.

This prevents unauthorized connection attempts while allowing legitimate communication.

5. Application-Layer Filtering

Application-layer filtering examines network traffic at the application level.

It helps identify and block malicious requests that may not be detected by basic port filtering.

Examples include:

- Blocking malicious HTTP/HTTPS requests.
- Detecting suspicious web traffic.
- Filtering unwanted or harmful email attachments.
- Blocking known malicious URLs and application content.

A Web Application Firewall (WAF) is deployed in the DMZ to protect web-facing services against common web attacks.

6. Firewall Security Policies

The following security policies are applied:

1. Default Deny: Block all traffic unless it is explicitly permitted.
2. Least Privilege: Allow only the minimum access required by each service.
3. Network Segmentation: Separate the DMZ, employee network, application servers, and database servers.
4. Secure VPN: Use encrypted IPsec VPN communication between the on-premises network and Cloud VPC.
5. Access Control: Restrict administrative access to authorized personnel.
6. Logging and Monitoring: Record firewall events and send relevant logs to the SIEM system.
7. Regular Updates: Review firewall rules and update security policies regularly.

7. Conclusion

The proposed firewall rules provide multiple layers of protection for the hybrid cloud network. Perimeter filtering, internal segmentation, cloud security controls, stateful inspection, and application-layer filtering help prevent unauthorized access and protect sensitive information.

These security policies support confidentiality, integrity, and availability across the on-premises and cloud environments.