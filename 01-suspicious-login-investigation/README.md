# Project 1: Suspicious Login Investigation

## Objective
Learn how a SOC Analyst investigates repeated failed login attempts and identifies potentially suspicious authentication activity.

## Scenario
A fictional user has multiple failed login attempts followed by a successful login. The goal is to review the available evidence and decide whether further investigation is required.

## Tools
- GitHub
- CSV authentication logs
- Microsoft Sentinel and Microsoft Entra ID (planned for a later stage)

## Investigation Steps
1. Review the authentication events.
2. Identify repeated failed login attempts.
3. Check whether a successful login follows the failures.
4. Assess possible false positives.
5. Recommend additional investigation steps.

## Findings
To be completed after analysing the sample authentication logs.

## Recommended Actions
- Verify the activity with the user.
- Review the source IP address and sign-in details.
- Check MFA and Conditional Access results where available.
- Investigate related authentication events before concluding that an account is compromised.

## Limitations
This project uses fictional sample data. It does not establish that a real account has been compromised.

## Learning Outcome
Understand the basic workflow of a SOC authentication investigation before moving to Microsoft Sentinel and Entra ID.
