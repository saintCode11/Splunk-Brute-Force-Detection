# Splunk Brute-Force Attack Detection

## Project Overview

This cybersecurity project focuses on detecting potential brute-force attacks by analyzing simulated Windows authentication logs using Splunk Enterprise.

The purpose of this project is to develop practical skills relevant to a Security Operations Center (SOC) analyst.

## Project Objectives

- Import simulated Windows security logs into Splunk.
- Identify failed authentication attempts.
- Investigate suspicious IP addresses.
- Develop brute-force detection queries.
- Create a security monitoring dashboard.
- Document security investigation findings.

## Tools and Technologies

- Splunk Enterprise
- Windows
- Search Processing Language (SPL)
- Windows Security Event Logs
- GitHub

## Detection Methodology

Windows Event ID 4625 represents a failed login attempt, while Event ID 4624 represents a successful login.

The detection rule identifies source IP addresses responsible for five or more failed authentication attempts within a five-minute time bucket.

## Investigation Results
During the investigation, nine simulated Windows authentication events were analyzed using Splunk Enterprise. Seven failed login attempts and two successful login attempts were identified.

The source IP address 192.168.1.50 was flagged as suspicious after generating six failed login attempts against the administrator account within 74 seconds. This activity exceeded the established detection threshold of five failed login attempts within a five-minute time bucket, indicating a potential brute-force attack.

The source IP address 192.168.1.20 generated only one failed login attempt and did not exceed the detection threshold.

The investigation demonstrated how Splunk can be used to monitor authentication activity, identify suspicious behavior, and detect potential security threats.

## Screenshots

<img width="1858" height="977" alt="image" src="https://github.com/user-attachments/assets/719d062e-693b-4ddf-a22c-c9663e71a51d" />

<img width="1857" height="965" alt="image" src="https://github.com/user-attachments/assets/1650ad49-1c2e-4680-a80a-855430da4c18" />


## Skills Developed

- Security Information and Event Management (SIEM)
- Security log analysis
- Threat detection
- Alert triage
- Security investigation
- Technical documentation

## Disclaimer

This project uses simulated security data in a controlled educational environment.
