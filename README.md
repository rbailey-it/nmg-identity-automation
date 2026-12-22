# NMG Identity Automation with Powershell

PowerShell tooling for identity lifecycle management, built for a fictional company called 
Northstar Medical Group.

## The Problem

Northstar lacked an automated way to spot and clean up accounts for departed staff. 
Offboarding depended entirely on one person emailing IT whenever someone left the 
company. After she retired, those emails stopped going out—and the gap went unnoticed for 102 
days.

Fixing the backlog by hand took 11 hours spread over 4 days and uncovered 23 stale 
accounts. Even after all that manual work, the audit still missed accounts with unrecorded 
departures, contractors who were never listed in payroll, and unused service accounts that 
were never tied to an employee.

## The Approach

Instead of comparing IT user lists against HR payroll spreadsheets, the scripts in this project 
ask the main directory server (the domain controller) directly for the last time each account 
logged in. Because this login date is tracked automatically by the system, it reliably spots 
unused accounts even if offboarding paperwork wasn't filed or a person's name doesn't 
match between HR and IT records.

## Tools

### Find-StaleAccounts.ps1

Identifies enabled accounts that have not authenticated within a given
number of days, including accounts that have never authenticated.
Exports a timestamped CSV plus a summary recording the exact query used.

    .\Find-StaleAccounts.ps1
    .\Find-StaleAccounts.ps1 -Days 30
    .\Find-StaleAccounts.ps1 -Days 180 -IncludeDisabled

| Parameter | Type | Default | Description |
|---|---|---|---|
| `-Days` | int | 90 | Days without authentication before an account is considered stale |
| `-ReportPath` | string | C:\Reports | Where reports are written |
| `-IncludeDisabled` | switch | off | Include disabled accounts in results |

**Output:** a timestamped CSV of findings, and a summary file recording
the question that produced them so the report can be reproduced.

## Repository Structure

    Scripts/        PowerShell tools
    Documentation/  Runbooks and process documentation
    Evidence/       Sample output and verification screenshots
    Logs/           Execution logs

## Environment

Windows Server with Active Directory Domain Services.
Requires the ActiveDirectory PowerShell module.

## About

Built during the TotalThreat 30-Day Challenge in a simulated
healthcare environment. Northstar Medical Group is fictional.

Author: Rasheed Bailey
