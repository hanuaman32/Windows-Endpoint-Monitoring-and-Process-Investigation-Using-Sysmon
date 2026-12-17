# Windows Endpoint Monitoring and Process Investigation Using Sysmon

**My First Hands-on SOC Analyst Project**

## Project Overview

This is my first hands-on SOC project using Microsoft Sysmon. The purpose of this project was to understand how endpoint monitoring works, how custom XML rules affect log collection, and how a SOC Analyst investigates process activities.

I performed this experiment on my personal Windows machine for educational purposes.

## Tools and Technologies

- Microsoft Sysmon
- Windows 11
- Windows Event Viewer
- PowerShell
- XML
- SHA256 Hashing

## What I Did

- Analysed the existing Sysmon configuration.
- Studied the Sysmon XML schema.
- Created my own custom XML configuration.
- Validated and applied the configuration.
- Tested process creation monitoring.
- Investigated Sysmon Event ID 1.
- Analysed parent-child process relationships.
- Learned about event correlation using Process GUID.
- Studied configuration rollback.

## Testing Results

| Application | Monitoring Result |
|---|---|
| CMD | Recorded |
| PowerShell | Recorded |
| Notepad | Not recorded |
| Calculator | Not recorded |

The experiment helped me understand how configuration changes can affect endpoint monitoring visibility.

## Key Findings

- Sysmon filtering rules control which activities are recorded.
- PowerShell execution alone does not indicate malicious activity.
- Process GUID is useful for investigating process relationships.
- No malicious activity was confirmed during this experiment.

## Repository Contents

- **Configurations:** Custom Sysmon XML configuration.
- **Screenshots:** Before and after configuration evidence.
- **Investigation:** Detailed investigation report with screenshots, commands, testing results, and learning outcomes.

Raw event logs are not included. Selected event details and screenshots are available in the investigation report.

## Skills Developed

- Endpoint Monitoring
- Windows Log Analysis
- Sysmon Configuration
- XML Rule Writing
- PowerShell
- Process Investigation
- Event Correlation
- Troubleshooting
- Technical Documentation

## Conclusion

This project helped me move from theoretical knowledge to practical SOC investigation. My main focus was to understand the purpose behind each step instead of simply following commands.

## Author

**Kriti Kumari**

SOC Trainer | Aspiring SOC Analyst
