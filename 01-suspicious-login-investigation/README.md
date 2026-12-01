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
## Findings

### 1. Repeated Failed Login Attempts
The user `alice` had three consecutive failed login attempts between 09:00 and 09:02 from the same source IP address, `192.0.2.10`.

### 2. Successful Login After Failed Attempts
A successful login for `alice` was recorded at 09:04 from the same source IP address. This pattern requires further investigation.

### 3. Initial Risk Assessment
The activity is potentially suspicious, but the available sample logs do not prove that the account was compromised. The failures could have resulted from incorrect passwords or other legitimate activity.

### 4. Recommended Investigation
- Verify the login activity with the account owner.
- Review the source IP address and authentication details.
- Check MFA and Conditional Access results where available.
- Review surrounding sign-in activity and related security alerts.
- Escalate if additional evidence indicates potential compromise.

### 5. Conclusion
The login sequence involving `alice` requires further investigation. Account compromise cannot be confirmed from the supplied sample data alone.

**Note:** This investigation uses fictional authentication events for learning purposes.

## Recommended Actions
- Verify the activity with the user.
- Review the source IP address and sign-in details.
- Check MFA and Conditional Access results where available.
- Investigate related authentication events before concluding that an account is compromised.

## Limitations
This project uses fictional sample data. It does not establish that a real account has been compromised.

## Learning Outcome
Understand the basic workflow of a SOC authentication investigation before moving to Microsoft Sentinel and Entra ID.
