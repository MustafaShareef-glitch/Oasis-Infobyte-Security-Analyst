# Common Network Security Threats

**Internship:** Oasis Infobyte  
**Domain:** Cybersecurity – Security Analyst  
**Task:** Task 4  
**Author:** Mohammed Mustafa Shareef  

## 1. Introduction

Network security is an essential part of protecting computer systems, servers, and digital communication. Today, organisations depend heavily on networks to store, process, and exchange sensitive information.

Cybercriminals use different techniques to attack networks, steal confidential information, interrupt services, and gain unauthorised access.

Some common network security threats include Distributed Denial of Service (DDoS), Man-in-the-Middle (MITM), IP Spoofing, and DNS Poisoning.

Understanding these threats and implementing suitable security measures helps organisations protect their systems, maintain data confidentiality and integrity, and ensure network availability.

## 2. DoS and DDoS Attacks

### 2.1 What is a DoS Attack?

A Denial of Service (DoS) attack is a cyberattack in which an attacker attempts to make a website, server, or network unavailable to legitimate users.

The attacker sends excessive requests or malicious traffic to overload the target system.

### 2.2 What is a DDoS Attack?

A Distributed Denial of Service (DDoS) attack is similar to a DoS attack, but it originates from multiple compromised devices.

These devices are often controlled through a botnet, allowing attackers to generate enormous amounts of traffic from many different sources.

### 2.3 How Does It Work?

1. An attacker compromises multiple devices.
2. The infected devices become part of a botnet.
3. The attacker commands these devices to send requests towards a target server.
4. The server or network becomes overloaded.
5. Legitimate users experience slow connections or complete service interruption.

### 2.4 Real-World Example

In October 2016, the Mirai botnet launched a major DDoS attack against Dyn, a DNS service provider. The attack disrupted access to several popular websites.

Mirai infected Internet of Things (IoT) devices, such as routers and cameras, by taking advantage of weak or default login credentials. The compromised devices were then used together to generate attack traffic. This incident demonstrated how insecure IoT devices can contribute to large-scale cyberattacks. [1]

### 2.5 Impact

- Website and service downtime.
- Financial losses for organisations.
- Damage to business reputation.
- Loss of customer trust.
- Disruption of important online services.

### 2.6 Prevention and Mitigation

1. Use DDoS protection services to detect and filter malicious traffic.
2. Implement firewalls, traffic filtering, and rate limiting.
3. Monitor network traffic continuously and maintain an incident response plan.
4. Secure IoT devices by changing default passwords and installing security updates.

## 3. Man-in-the-Middle (MITM) Attacks

### 3.1 What is a MITM Attack?

A Man-in-the-Middle (MITM) attack occurs when an attacker secretly positions themselves between two communicating parties. The attacker may intercept, monitor, or alter the information exchanged without the parties realising it.

For example, an attacker on an unsecured public Wi-Fi network may attempt to intercept communication between a user's device and a website.

### 3.2 How Does It Work?

1. Two parties begin communicating over a network.
2. The attacker gains a position between the communicating parties.
3. The attacker intercepts the data being exchanged.
4. Depending on the attack, the attacker may read or modify the information.
5. The communication may continue without either party noticing the interception.

### 3.3 Real-World Example

The 2013 Belgacom incident, also known as Operation Socialist, involved the compromise of systems belonging to the Belgian telecommunications company Belgacom. Reporting based on leaked intelligence documents described how attackers used a technique known as a Quantum Insert to redirect targeted employees' web requests to malicious pages, allowing malware to be installed on their computers.

This example involved a man-in-the-middle-style interception technique during the delivery of malicious web content. It should not be interpreted as proof that every part of the wider Belgacom intrusion was a conventional MITM attack. [2]

### 3.4 Impact

- Theft of login credentials and confidential information.
- Exposure of private communications.
- Modification of data during transmission.
- Financial fraud and identity theft.
- Loss of trust in online services.

### 3.5 Prevention and Mitigation

1. Use HTTPS websites and avoid entering sensitive information on insecure websites.
2. Avoid using public Wi-Fi for sensitive activities, or use a trusted VPN where appropriate.
3. Use strong encryption and secure communication protocols.
4. Verify website certificates and do not ignore browser security warnings.
5. Enable multi-factor authentication (MFA) for important accounts.

## 4. IP Spoofing

### 4.1 What is IP Spoofing?

IP Spoofing is a technique in which an attacker changes or forges the source IP address in network packets to make them appear as though they came from another device or network.

Attackers may use IP spoofing to hide the true origin of traffic, impersonate another system, or support other attacks such as certain types of denial-of-service attacks.

### 4.2 How Does It Work?

1. The attacker creates network packets with a forged source IP address.
2. The packets are sent towards a target or another network service.
3. The receiving system sees the forged address as the packet's claimed source.
4. If the network does not properly validate the traffic, the spoofed packets may be accepted or forwarded.
5. The technique may be used to hide the attacker's identity or direct responses towards a victim.

### 4.3 Real-World Example

On 28 February 2018, GitHub experienced a large DDoS attack that used Memcached servers for traffic amplification. In this type of attack, an attacker sends requests to exposed Memcached servers using the victim's IP address as the forged source address. The servers then send much larger responses towards the victim.

GitHub reported that the attack peaked at approximately 1.35 terabits per second and was mitigated with help from its network partners. This incident demonstrates how IP spoofing can be used as part of a reflection and amplification DDoS attack. [3]

### 4.4 Impact

- Hiding the actual source of malicious traffic.
- Supporting reflection and amplification DDoS attacks.
- Impersonation of trusted IP addresses in networks that lack proper validation.
- Disruption of network services.
- Difficulty identifying the true origin of an attack.

### 4.5 Prevention and Mitigation

1. Configure ingress and egress filtering to block packets with invalid or unauthorised source addresses.
2. Use firewalls and network access control rules.
3. Apply anti-spoofing measures on routers and network gateways.
4. Monitor unusual traffic patterns and investigate suspicious packets.
5. Work with internet service providers that implement source-address validation practices.

## 5. DNS Poisoning

### 5.1 What is DNS Poisoning?

DNS Poisoning, also known as DNS Cache Poisoning, is an attack in which an attacker introduces false DNS information into a DNS resolver's cache.

The Domain Name System (DNS) translates domain names, such as example.com, into IP addresses. If a resolver stores incorrect information, users may be directed to a fraudulent or malicious website instead of the intended destination.

### 5.2 How Does It Work?

1. A user or device requests the IP address of a domain name.
2. A DNS resolver attempts to find the correct DNS information.
3. An attacker attempts to insert a forged DNS response into the resolver's cache.
4. If the forged response is accepted, the resolver stores the incorrect information.
5. Other users relying on that cache may be directed to the wrong destination until the false record expires or is removed.

### 5.3 Real-World Example

In 2008, a serious DNS cache-poisoning weakness became widely known through research by security researcher Dan Kaminsky. The issue was assigned CVE-2008-1447 and affected several DNS implementations.

The weakness involved the difficulty of reliably matching DNS responses to the original queries, including insufficient randomness in transaction IDs and source ports in affected systems. A successful attack could allow forged DNS information to be stored in a resolver's cache, potentially redirecting users to incorrect destinations. [4] [5]

### 5.4 Impact

- Users may be redirected to fake or malicious websites.
- Login credentials and personal information may be stolen.
- Email and other network traffic may be redirected.
- Organisations may suffer reputational and financial damage.
- Users may lose trust in affected online services.

### 5.5 Prevention and Mitigation

1. Enable DNS Security Extensions (DNSSEC) where supported to help validate DNS data.
2. Keep DNS server software updated with security patches.
3. Use trusted DNS resolvers and secure DNS configurations.
4. Apply source-port randomisation and other resolver security protections.
5. Monitor DNS activity and investigate unexpected changes to DNS records.

## 6. Comparison of Network Security Threats

| Threat | Attack Vector | Who Is at Risk? |
|---|---|---|
| DoS/DDoS | Excessive or distributed traffic | Websites, servers, organisations |
| MITM | Interception of communication | Individuals, businesses |
| IP Spoofing | Forged source IP addresses | Networks, servers, internet users |
| DNS Poisoning | False DNS information | Website visitors, DNS resolvers |

### Difficulty and Mitigation Comparison

| Threat | General Difficulty to Execute | General Ease of Mitigation |
|---|---|---|
| DoS/DDoS | Medium to High | Medium |
| MITM | Medium | Medium |
| IP Spoofing | Medium | Medium |
| DNS Poisoning | Medium to High | Medium |

**Note:** These ratings are general estimates for educational comparison. Actual difficulty and mitigation depend on the attacker's resources, the target environment, and the security controls in place.

## 7. Conclusion

Network security threats are a major concern for individuals and organisations. Attacks such as DDoS, MITM, IP Spoofing, and DNS Poisoning can affect the confidentiality, integrity, and availability of information.

Network administrators should follow these important security practices:

1. Regularly monitor network traffic and identify suspicious activities.
2. Implement firewalls, encryption, DNSSEC, and appropriate security configurations.
3. Regularly update systems and network devices.
4. Use strong authentication and educate employees about cybersecurity threats.
5. Maintain an incident response plan to handle security incidents effectively.

A strong network security strategy requires continuous monitoring, preventive measures, security awareness, and timely incident response.

By understanding these threats and applying appropriate security controls, organisations can reduce cyber risks and protect their digital infrastructure.

## 8. References

1. **CISA / National Security Telecommunications Advisory Committee** – *Report to the President on Internet and Communications Resilience* (describes the October 2016 Mirai DDoS attack against Dyn).  
   https://www.cisa.gov/sites/default/files/publications/NSTAC%20Report%20to%20the%20President%20on%20ICR%20FINAL%20%2810-12-17%29%20%281%29-%20508%20compliant_0.pdf

2. **The Intercept** – *The Inside Story of How British Spies Hacked Belgium's Largest Telco* (Operation Socialist / Belgacom).  
   https://theintercept.com/2014/12/13/belgacom-hack-gchq-inside-story/

3. **GitHub** – *February 28th DDoS Incident Report* (Memcached amplification attack).  
   https://github.blog/news-insights/company-news/ddos-incident-report/

4. **Internet Systems Consortium (ISC)** – *CVE-2008-1447: DNS Cache Poisoning Issue ("Kaminsky bug")*.  
   https://kb.isc.org/docs/aa-00924

5. **CERT Coordination Center (CERT/CC)** – *VU#800113: Multiple DNS Implementations Vulnerable to Cache Poisoning*.  
   https://kb.cert.org/vuls/id/800113

6. **Microsoft** – *Security Bulletin MS08-037* (DNS vulnerabilities including CVE-2008-1447).  
   https://learn.microsoft.com/en-us/security-updates/securitybulletins/2008/ms08-037
