# Authorisation and Scope

> TEMPLATE — complete and obtain approval before testing. Do not assume that this document itself grants permission.

## Assessment
- Module: AICS205
- Project title: AI-Assisted Cybersecurity Assessment in a Controlled Virtual Environment
- Student: [Student name]
- Assessor/supervisor: [Name]
- Approval date: [Date]
- Approved testing window: [Start/end date and time, including timezone]

## Authorised environment
- Virtual machine(s): [Names/roles]
- Lab network/subnet: [Approved lab-only range]
- Target host(s): [Lab hostnames/IPs]
- Services in scope: [Explicit list]
- SSH endpoint and tunnel purpose: [Details]
- Test data: [Synthetic/bounded dataset identifier]

## Permitted activities
[List only activities explicitly approved for this assessment.]

## Out of scope
- Public IP addresses and internet-facing third-party systems.
- Any host, account, service or dataset not listed above.
- Denial-of-service, destructive changes, persistence or credential harvesting.
- Use of real credentials, private keys or personal data.

## Controls and stop conditions
- Use an isolated virtual network and synthetic test data.
- Stop if a test affects a system outside the approved scope or causes unexpected disruption.
- Notify the supervisor of unexpected impact or suspected exposure.
- Store secrets outside the repository and redact sensitive identifiers in submission copies.

## Sign-off
Student: ____________________  Date: __________

Supervisor/authorising person: ____________________  Date: __________
