# Case Study: Securing the SIST Lab Network
## The Problem
The state Institute of Science and Technology (SIST) operates a distributed federal research network spanning from Headquearters, a Government Liaison Office, A research Lab, and remote satellite-connected field team. The Research Lab processes high-integrity, high-availability data including, Space Operations, Energy, and General Science and Innovation. Alongside sensitive encryption and fundamental research software.

Because field teams route internet traffic back through the Research Lab and the agency is transitioning toward hybrid cloud storage to handle rapid data growth, the network faced several critical risks:
* Unencrypted Transit and Interception:
* Privilege And Insider Risk:
* Organizational Change Risk:

Without a formal authorization package, leadership lacked visibility into baseline security requirements, technical enforcement gaps, and ongoing complaince posture.

---

## How I Solved It
I executed a structured 7-step NIST SP 800-37 Rev. 2 assessment to bring the Research Lab network from initial scoping to continuous monitoring:

1. Prepare: Mapped key RMF governance roles across the executive org chart (Authorizing Official, System Owner, System Security Officer, and internal/external stakeholders) and defined the authorization boundary separate from the Lab, Headquarters, and Field Teams.
2. Categorize: Applied NIST SP 800-60 across all three SIST sites to establish FIPS 199 impact levels. The Research Lab scored Moderate Confidentiality, High Integrity, and High Availability, establishing a high overall baseline via the high-water mark principle.
3. Select: Adopted the NIST SP 800-53B high baseline and tailored the access controls (AC) family using scoping considerations-designating common inherited controls (using Active Directory), hybrid controls tailored to VPN, and mobile field devices.
4. Implement: Translated high-level NIST controls into concrete technical benchmarks using DISA STIGS, including FIPS-validated VPN authentication ('V-207191'), automated session locking (V-203598), strict traffic flow enforcement (V-207184), delegation bans (V-243470), least privilege (V-203695), separation of duties (V-270572, and clock synchronization to mitigate replay attacks (V-73367)
5. Assess and Authorization: Built NIST SP 800-53A assessment plan pairing Examine, Interview, and Test procedures with defined reviews, and established a DCSA-aligned POA&M to track control deficiencies, remediation costs, and target completion dates.
6. Monitor: Designed a Tier 3 (Information System Level) ISCM strategy aligned with NIST 800-137 using automated SCAP scanning, and documented a change-impact trigger system re-authorization upon completion of the regional office consolation.  

---
## What I learned
* Translating Policy into Engineering: Writing compliance policy is only half the job. Mapping NIST controls directly to verifiable DISA STIG IDs bridges the gap between GRC analysts and system engineers.
* Distinguishing Control Providers from Controls: early in scoping, it is easy to confuse infrastructure components (like Active Directory or firewalls) with common controls. Separating the common control provider from the inherited control (like AC-2 Account Management) keeps SSP inheritance documentation accurate.
* Authorization Is Not a One Time Event: Real world business shifts. Like closing a regional office and migrating its hardware. This directly alters the system boundary and information types, forcing a structured re-evaluation of the SSP, categorization, and POA&M.
