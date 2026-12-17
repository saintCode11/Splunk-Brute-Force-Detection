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

[Insert your actual investigation results here.]

## Screenshots

[Insert screenshots of your Splunk searches, results and dashboard.]

## Skills Developed

- Security Information and Event Management (SIEM)
- Security log analysis
- Threat detection
- Alert triage
- Security investigation
- Technical documentation

## Disclaimer

This project uses simulated security data in a controlled educational environment.
