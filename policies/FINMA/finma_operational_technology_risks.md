# FINMA Policy: Operational & Technology Risks

## Overview

This document summarizes FINMA's supervisory practice regarding operational risk management, operational resilience, ICT risk management, cyber security, and outsourcing for banks and insurance companies in Switzerland.

---

## Primary Circulars Covered

### Circular 2023/01 - Operational Risks and Resilience – Banks
- **Status**: In force since 1 January 2024 (published 13 December 2022)
- **Scope**: All banks subject to supervision
- **Purpose**: Principle-based, technology-neutral framework for managing operational risks and ensuring resilience
- **Key Updates**: Incorporates Basel Committee principles on operational resilience, critical data management, ICT/cyber risks

### Circular 2018/03 - Outsourcing - Banks and Insurance Companies
- **Status**: In force
- **Scope**: Banks, securities dealers, insurance companies, and financial groups
- **Purpose**: Requirements for outsourcing and use of external service providers

### Circular 2008/21 - Operational Risks Banks
- **Status**: Superseded by Circular 2023/01 (retained for reference)
- **Note**: Historical framework for operational risk management

---

## Key Requirements and Guidelines

## PART 1: OPERATIONAL RISK MANAGEMENT

### 1. Operational Risk Framework

#### Definition
Operational risk is the risk of loss resulting from inadequate or failed internal processes, people, systems, or from external events. This includes legal risk but excludes strategic and reputational risk.

#### Risk Categories

**Internal Processes:**
- Process design flaws
- Execution errors
- Control failures
- Documentation deficiencies

**People:**
- Human error
- Internal fraud
- Unauthorized activities
- Key person dependencies

**Systems:**
- IT system failures
- Data corruption or loss
- Cyber attacks
- Technology changes

**External Events:**
- Natural disasters
- Pandemics
- External fraud
- Third-party failures
- Legal/regulatory changes

#### Governance Structure

**Board of Directors:**
- Approve operational risk appetite and framework
- Receive regular reports on operational risk profile
- Ensure adequate resources for operational risk management

**Senior Management:**
- Implement operational risk framework
- Foster risk awareness culture
- Ensure timely escalation of significant events

**First Line (Business Units):**
- Identify and assess operational risks
- Implement controls
- Monitor control effectiveness

**Second Line (Risk Management):**
- Define operational risk framework and methodologies
- Independent challenge and oversight
- Aggregate risk reporting

**Third Line (Internal Audit):**
- Independent assurance on framework effectiveness
- Audit of controls and processes

#### Practical Example
```
Universal Bank Operational Risk Framework:

Governance:
Board Risk Committee:
- Quarterly operational risk reports
- Annual approval of risk appetite
- Review of significant incidents (losses > CHF 1m)

CRO Organization:
- Operational Risk Manager (reports to CRO)
- 4 specialists covering:
  * Process and control risk
  * IT and cyber risk
  * Business continuity
  * Third-party risk

Business Units (First Line):
- Risk & Control Self-Assessments (RCSA) twice yearly
- Incident reporting within 24 hours
- Key Risk Indicators (KRIs) monitored monthly
- Control testing quarterly

Risk Appetite Statement:
- Maximum acceptable single loss: CHF 5 million
- Maximum annual operational losses: CHF 20 million
- Critical system availability: 99.9%
- Recovery Time Objective for critical functions: 4 hours
- Maximum customer data breach: Zero tolerance
```

### 2. Risk Identification and Assessment

#### Risk and Control Self-Assessment (RCSA)

**Process:**
1. **Risk Identification**: Workshops with business units to identify risks
2. **Risk Assessment**: Evaluate likelihood and impact
3. **Control Mapping**: Identify existing controls
4. **Gap Analysis**: Assess control effectiveness
5. **Action Plans**: Remediate control gaps
6. **Monitoring**: Track implementation

**Frequency:** At minimum annually, more frequently for high-risk areas

**Risk Scoring:**
```
Likelihood Scale:
1 - Rare: < 5% probability in 1 year
2 - Unlikely: 5-25% probability
3 - Possible: 25-50% probability
4 - Likely: 50-75% probability
5 - Almost Certain: > 75% probability

Impact Scale:
1 - Insignificant: < CHF 100k loss
2 - Minor: CHF 100k - 500k
3 - Moderate: CHF 500k - 2m
4 - Major: CHF 2m - 10m
5 - Severe: > CHF 10m

Risk Score = Likelihood × Impact
```

#### Key Risk Indicators (KRIs)

**Purpose:** Early warning signals of increasing operational risk

**Examples:**

Process Risks:
- Number of failed transactions
- Error rates in payments/settlements
- Number of customer complaints
- Regulatory inquiries

People Risks:
- Employee turnover in critical roles
- Training completion rates
- Number of policy violations
- HR incidents

System Risks:
- System downtime hours
- Number of IT incidents
- Patch management compliance
- Cyber security events

External Risks:
- Third-party audit findings
- Service level agreement breaches
- Fraud attempts detected

#### Practical Example
```
Private Bank RCSA Example - Client Onboarding Process:

Risk Identified:
"Inadequate customer due diligence leading to AML breach"

Assessment:
- Likelihood: 3 (Possible) - Complex beneficial ownership structures
- Impact: 5 (Severe) - Regulatory fines, reputational damage
- Inherent Risk Score: 15 (High)

Existing Controls:
1. Mandatory CDD checklist (Preventive)
2. Four-eyes approval for account opening (Preventive)
3. Automated sanctions screening (Preventive)
4. Monthly compliance review of new accounts (Detective)
5. Annual AML training (Preventive)

Control Effectiveness Assessment:
- Controls 1, 2, 3, 5: Effective
- Control 4: Partially effective (only 50% of accounts reviewed)

Residual Risk:
- Likelihood: 2 (Unlikely)
- Impact: 5 (Severe)
- Residual Risk Score: 10 (Medium)

Action Plan:
- Increase monthly compliance review to 100% of accounts
- Owner: Head of Compliance
- Deadline: 3 months
- Status: In progress

KRIs for Monitoring:
- % of accounts with complete CDD: Target >99%
- Time to complete CDD: Target <5 days
- % of accounts reviewed by compliance: Target 100%
- Number of sanctions screening alerts: Trend monitoring
```

### 3. Incident Management

#### Incident Classification

**Severity Levels:**

**Critical (P1):**
- Major system outage affecting critical functions
- Significant data breach
- Regulatory reportable event
- Estimated loss > CHF 1 million

**High (P2):**
- Partial system degradation
- Control failure with potential material impact
- Estimated loss CHF 100k - 1m

**Medium (P3):**
- Minor system issues
- Control deficiencies with limited impact
- Estimated loss CHF 10k - 100k

**Low (P4):**
- Minimal impact incidents
- Near misses
- Estimated loss < CHF 10k

#### Incident Response Process

1. **Detection and Reporting**
   - Immediate reporting of all incidents
   - Escalation protocols based on severity
   - 24/7 incident hotline

2. **Assessment**
   - Impact analysis (financial, operational, reputational, regulatory)
   - Root cause identification
   - Affected systems/processes/customers

3. **Containment and Response**
   - Immediate actions to contain incident
   - Activation of business continuity/disaster recovery plans
   - Communication to stakeholders

4. **Recovery**
   - Restore normal operations
   - Verify system integrity
   - Monitor for recurrence

5. **Post-Incident Review**
   - Root cause analysis
   - Lessons learned
   - Corrective actions
   - Update risk assessments and controls

6. **Regulatory Reporting**
   - Notify FINMA within 24 hours for cyber attacks (effective)
   - Regular operational loss reporting
   - Material incident disclosure

#### Practical Example
```
Retail Bank Cyber Incident Response:

Incident: Phishing attack targeting customer credentials

Timeline:

T+0 hours (Detection):
- Customer reports suspicious email
- Security team investigates
- Identifies widespread phishing campaign
- Classification: P1 (Critical) - Cyber attack

T+2 hours (Assessment):
- 1,500 phishing emails sent to customers
- 23 customers entered credentials
- Fraud team identifies 5 unauthorized transactions totaling CHF 45,000
- Estimated total exposure: CHF 200,000

T+4 hours (Containment):
- All 23 accounts temporarily frozen
- Email filters updated to block phishing domain
- Enhanced monitoring on customer accounts activated
- Crisis management team convened

T+8 hours (Communication):
- Affected customers contacted
- FINMA notified (within 24-hour requirement)
- Internal communication to all staff

T+24 hours (Recovery):
- Customer accounts reviewed and unfrozen (with new credentials)
- Fraud losses confirmed at CHF 45,000
- Insurance claim initiated

T+1 week (Review):
- Root cause: Successful social engineering
- Contributing factors: Lack of multi-factor authentication
- Corrective actions:
  * Implement MFA for online banking (3 months)
  * Enhanced customer security awareness campaign
  * Improved email filtering
  * Additional staff training on phishing

Incident Record:
- Date: [Date]
- Severity: P1
- Category: External fraud / Cyber
- Financial Impact: CHF 45,000 (net of insurance: CHF 25,000)
- Customer Impact: 23 customers
- Regulatory Reporting: FINMA notified on [Date+8hrs]
- Status: Closed with corrective actions in progress
```

---

## PART 2: OPERATIONAL RESILIENCE

### 4. Critical Functions and Tolerance for Disruption

#### Definition of Critical Functions

A function is critical if its disruption would:
- Materially impact clients' ability to access deposits or make payments
- Threaten the bank's financial position or viability
- Undermine financial stability
- Result in significant regulatory sanctions

#### Identifying Critical Functions

**Assessment Criteria:**
- Revenue dependency
- Number of customers affected
- Availability of substitutes
- Time sensitivity
- Regulatory requirements
- Systemic importance

**Common Critical Functions:**
- Payment processing
- Cash withdrawals
- Securities settlement
- Custody services
- Critical lending activities

#### Tolerance for Disruption

**Definition:** Maximum tolerable period that a critical function can be disrupted before causing unacceptable consequences

**Key Parameters:**

**Recovery Time Objective (RTO):**
Maximum acceptable time to restore the critical function

**Recovery Point Objective (RPO):**
Maximum acceptable data loss measured in time

**Minimum Service Level:**
Reduced service level acceptable during disruption (e.g., 50% of normal capacity)

**Board Approval Required:** Tolerance levels must be approved by Board of Directors

#### Practical Example
```
Cantonal Bank Critical Functions Analysis:

Critical Function 1: Payment Processing
Criticality Assessment:
- Revenue: 15% of total income
- Customers affected: 200,000 retail and corporate clients
- Substitutes: Limited (customers rely on bank for daily payments)
- Time sensitivity: High (daily business operations depend on payments)
- Regulatory: Yes (systemically important payment system participant)

Tolerance for Disruption:
- RTO: 4 hours (business hours), 8 hours (non-business hours)
- RPO: 0 minutes (real-time replication)
- Minimum Service Level: 70% of normal capacity
- Maximum Acceptable Disruption: 4 hours before severe consequences

Board-Approved Tolerance: ✓ Approved [Date]

Critical Function 2: Online/Mobile Banking
Criticality Assessment:
- Revenue: 5% of income (enables other services)
- Customers affected: 150,000 active users
- Substitutes: Branch network, phone banking
- Time sensitivity: Medium (alternatives available)
- Regulatory: No direct regulatory requirement

Tolerance for Disruption:
- RTO: 12 hours (business hours), 24 hours (weekend)
- RPO: 15 minutes
- Minimum Service Level: Read-only access acceptable
- Maximum Acceptable Disruption: 12 hours

Board-Approved Tolerance: ✓ Approved [Date]

Critical Function 3: Securities Trading & Settlement
Criticality Assessment:
- Revenue: 20% of income
- Customers affected: 15,000 trading clients
- Substitutes: None (time-sensitive market access)
- Time sensitivity: Critical (market hours)
- Regulatory: Yes (SIX participant, regulatory obligations)

Tolerance for Disruption:
- RTO: 2 hours during market hours
- RPO: 0 minutes (synchronous replication)
- Minimum Service Level: Emergency trading only (client service)
- Maximum Acceptable Disruption: 2 hours

Board-Approved Tolerance: ✓ Approved [Date]

Non-Critical Function: Marketing Website
- RTO: 5 business days
- RPO: 24 hours
- Rationale: No impact on critical operations
```

### 5. Operational Resilience Testing

#### Scenario-Based Testing

**Requirement:** Test ability to restore critical functions under severe but plausible scenarios

**Scenarios to Test:**

**Technology Scenarios:**
- Data center failure
- Ransomware attack
- Critical application failure
- Network/telecommunications outage
- Cloud service provider failure

**People Scenarios:**
- Pandemic (staff unavailability)
- Loss of key personnel
- Strike or labor dispute

**Facility Scenarios:**
- Building inaccessible (fire, natural disaster)
- Regional disaster affecting multiple sites

**Third-Party Scenarios:**
- Critical vendor failure
- Payment system disruption
- Market infrastructure outage

#### Testing Approach

**Component Testing:**
- IT disaster recovery tests (quarterly)
- Application failover tests
- Backup restoration tests
- Individual control testing

**End-to-End Testing:**
- Full business continuity exercises (annually)
- Critical function restoration under scenario
- Involvement of all relevant teams
- Testing of communication plans

**Test Documentation:**
- Test objectives and scope
- Test scripts and scenarios
- Expected results vs. actual results
- Issues identified and remediation
- Lessons learned and improvements

#### Practical Example
```
Investment Bank Annual Resilience Testing Program:

Q1 Testing:
Component Test: Data center failover
- Scope: Trading platform failover to secondary data center
- Duration: 4 hours
- Participants: IT, Trading, Operations
- Results: RTO target 2 hours, Actual 2.5 hours
- Issues: Network latency higher than expected
- Action: Network optimization project initiated

Q2 Testing:
Scenario Test: Ransomware attack on critical systems
- Scenario: Trading and risk systems encrypted by ransomware
- Duration: 1 day exercise
- Participants: IT, Security, Trading, Risk, Legal, Communications
- Test Objectives:
  * Detect and contain ransomware
  * Restore systems from backup
  * Maintain critical trading function
  * Communication to regulators and clients

Results:
- Detection: 45 minutes (Target: 30 minutes) ❌
- Containment: 2 hours (Target: 2 hours) ✓
- System Restore: 6 hours (RTO: 4 hours) ❌
- Trading resumed: 6 hours (Tolerance: 2 hours) ❌
- Regulatory notification: 3 hours (Requirement: 24 hours) ✓

Key Findings:
1. Detection tools missed initial indicators
2. Backup restoration slower than expected
3. Alternative trading arrangements not fully tested
4. Communication templates needed updating

Action Plan:
- Enhance threat detection (EDR deployment) - 2 months
- Optimize backup/restore procedures - 1 month
- Establish backup trading arrangement with vendor - 3 months
- Update all crisis communication templates - 1 month
- Re-test scenario in Q4

Q3 Testing:
Component Test: Critical staff unavailability
- Scenario: Key operations team unavailable (pandemic)
- Test: Alternative staff execute critical processes
- Results: All critical processes executed successfully
- Gaps: Documentation needed updating for some processes

Q4 Testing:
End-to-End Test: Regional disaster simulation
- Scenario: Main office inaccessible, staff work from backup site
- Duration: 2-day exercise
- All critical functions tested
- Full crisis management team activation

Annual Test Summary Report to Board:
- Total tests conducted: 12
- Critical functions tested: 5 of 5 (100%)
- Tests meeting RTO targets: 9 of 12 (75%)
- High priority issues identified: 8
- Issues remediated: 6
- Open actions: 2 (on track for completion)

Board Assessment: Operational resilience framework adequate with improvements needed in detection and recovery times for cyber scenarios.
```

---

## PART 3: ICT AND CYBER RISK MANAGEMENT

### 6. ICT Risk Management Framework

#### Governance

**Board Responsibilities:**
- Approve ICT risk appetite and strategy
- Ensure adequate investment in ICT security
- Review ICT risk reports quarterly
- Approve critical technology initiatives

**CIO/CISO Responsibilities:**
- Implement ICT risk framework
- Manage ICT infrastructure and applications
- Ensure cyber security controls
- Report on ICT risks and incidents

#### ICT Risk Assessment

**Infrastructure Risks:**
- Hardware failures
- Network vulnerabilities
- Capacity constraints
- Technology obsolescence

**Application Risks:**
- Software bugs
- Integration issues
- Performance problems
- Security vulnerabilities

**Data Risks:**
- Data loss or corruption
- Unauthorized access
- Data quality issues
- Inadequate backup/recovery

**Cyber Security Risks:**
- External attacks (DDoS, malware, phishing)
- Internal threats
- Vulnerability exploitation
- Advanced persistent threats (APTs)

#### ICT Controls

**Preventive Controls:**
- Access controls (authentication, authorization)
- Network segmentation
- Firewalls and intrusion prevention
- Anti-malware solutions
- Encryption (data at rest and in transit)
- Secure development practices
- Patch management

**Detective Controls:**
- Security Information and Event Management (SIEM)
- Intrusion detection systems
- Log monitoring and analysis
- Vulnerability scanning
- Penetration testing
- Security audits

**Corrective Controls:**
- Incident response procedures
- Patch deployment
- System restoration
- Access revocation

#### Practical Example
```
Digital Bank ICT Risk Framework:

Governance Structure:
Board Technology Committee:
- Quarterly meetings
- Reviews: ICT strategy, major projects, risk reports, cyber incidents

Technology Leadership:
- CIO: Overall ICT strategy and operations
- CISO: Cyber security and information security
- Both report to CEO and Board Technology Committee

ICT Risk Appetite:
- Critical system availability: 99.95% (max 4.4 hours downtime/year)
- Security incidents: <10 per year (non-critical)
- Critical security incidents: Zero tolerance
- Data breaches: Zero tolerance
- Patch deployment: Critical patches within 7 days
- Vulnerability remediation: High-risk within 30 days

Key ICT Controls:

Access Management:
- Multi-factor authentication for all staff
- Privileged access management (PAM) for administrators
- Quarterly access reviews
- Immediate revocation upon termination

Network Security:
- Network segmentation (DMZ, internal, sensitive)
- Next-generation firewalls
- Intrusion prevention systems
- DDoS protection services

Endpoint Security:
- Endpoint detection and response (EDR) on all devices
- Anti-malware with real-time protection
- Device encryption mandatory
- Mobile device management (MDM)

Application Security:
- Secure development lifecycle (SDLC)
- Code reviews for all changes
- Automated security testing in CI/CD
- Annual penetration testing

Data Protection:
- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.3)
- Database activity monitoring
- Data loss prevention (DLP) tools

Monitoring and Detection:
- 24/7 Security Operations Center (SOC)
- SIEM correlating logs from all systems
- Automated threat intelligence feeds
- Quarterly vulnerability assessments

ICT Metrics (Monthly Reporting):
Metric                          Target    Actual   Status
System availability             99.95%    99.98%   ✓
Critical incidents               0         0       ✓
Security events detected        <100      78      ✓
Phishing tests passed           >90%      94%     ✓
Patches current                 >95%      97%     ✓
Vulnerability scan score        >90       92      ✓
```

### 7. Cyber Security Requirements

#### Defense-in-Depth Strategy

**Layer 1: Perimeter Defense**
- Firewalls
- DDoS protection
- Email security gateways
- Web application firewalls

**Layer 2: Network Security**
- Network segmentation
- Intrusion detection/prevention
- Network access control
- Secure remote access (VPN)

**Layer 3: Endpoint Security**
- Anti-malware
- Endpoint detection and response
- Device encryption
- Application whitelisting

**Layer 4: Application Security**
- Secure coding practices
- Application scanning
- Web application firewalls
- API security

**Layer 5: Data Security**
- Encryption
- Data loss prevention
- Database security
- Access controls

**Layer 6: Identity and Access Management**
- Multi-factor authentication
- Privileged access management
- Single sign-on
- Identity governance

#### Cyber Threat Intelligence

**External Threat Intelligence:**
- Subscribe to threat intelligence feeds
- Participate in industry information sharing (FS-ISAC)
- Monitor dark web for credential leaks
- Track relevant threat actors

**Internal Threat Analysis:**
- Analyze attack patterns from logs
- Identify emerging threats
- Vulnerability trend analysis
- User behavior analytics

#### Security Testing

**Vulnerability Assessments:**
- Quarterly automated scanning of all systems
- Monthly scanning of internet-facing systems
- Immediate scanning after significant changes

**Penetration Testing:**
- Annual external penetration test
- Annual internal penetration test
- Testing of specific applications before launch
- Red team exercises for mature programs

**Security Audits:**
- Annual IT security audit
- Compliance audits (PCI-DSS, ISO 27001 if applicable)
- Third-party security assessments

#### Cyber Incident Response

**FINMA Requirement:** Report effective cyber attacks to FINMA within 24 hours

**Incident Response Team:**
- Team Lead: CISO
- Members: IT Security, IT Operations, Legal, Communications, Business Representatives
- External: Forensics firm, Legal counsel (on retainer)

**Response Phases:**

1. **Preparation**
   - Incident response plan documented and tested
   - Tools and access prepared
   - Contact lists current

2. **Detection and Analysis**
   - Identify indicators of compromise
   - Determine scope and severity
   - Classify incident

3. **Containment**
   - Short-term containment (isolate affected systems)
   - System backup before forensics
   - Long-term containment (rebuild, patch, harden)

4. **Eradication**
   - Remove malware
   - Close vulnerabilities
   - Improve defenses

5. **Recovery**
   - Restore systems
   - Verify integrity
   - Monitor for recurrence

6. **Post-Incident Activity**
   - Document lessons learned
   - Update response procedures
   - Improve defenses
   - Regulatory reporting (FINMA within 24 hours if effective attack)

#### Practical Example
```
Securities Firm Cyber Incident - DDoS Attack:

Timeline:

Day 1, 09:00 (Detection):
- Public website becomes unavailable
- Monitoring alerts trigger
- NOC identifies DDoS attack (200 Gbps)

Day 1, 09:15 (Initial Response):
- Activate DDoS mitigation service
- Incident response team notified
- Classification: P1 (Critical) - Cyber attack

Day 1, 09:30 (Assessment):
- Attack targeting public website only
- Client portal and trading systems unaffected (separate infrastructure)
- Estimated duration: Unknown
- Customer impact: Website unavailable, no trading impact

Day 1, 10:00 (Containment):
- DDoS mitigation absorbing majority of attack
- Website restored with reduced functionality
- Enhanced monitoring of all internet-facing systems
- No evidence of intrusion attempt

Day 1, 11:00 (Communication):
- Internal: All staff notified
- External: Website banner explaining intermittent access
- Regulatory: Prepare FINMA notification

Day 1, 14:00 (FINMA Notification):
- Notification submitted within 24 hours
- Details: DDoS attack, website impact, no client trading affected
- Containment measures active

Day 2 (Recovery):
- Attack subsides
- Full website functionality restored
- Continued enhanced monitoring

Day 3-5 (Analysis):
- Attack forensics: Reflection/amplification attack
- No data breach or system compromise
- Targeted attack vs. opportunistic (undetermined)

Week 2 (Post-Incident):
- Lessons learned session
- Actions:
  * Increase DDoS mitigation capacity
  * Implement additional CDN for website
  * Enhance early warning detection
  * Update crisis communication procedures

FINMA Follow-Up Report (30 days):
- Detailed incident description
- Impact analysis: Limited (website only, 5 hours partial unavailability)
- Containment and remediation actions
- Improvements implemented
- Conclusion: Effective attack, adequately managed, resilience enhanced
```

---

## PART 4: CRITICAL DATA MANAGEMENT

### 8. Critical Data Requirements

#### Definition
Critical data is data whose loss, corruption, or unavailability would significantly impact the bank's ability to perform critical functions.

#### Identifying Critical Data

**Assessment Criteria:**
- Required for critical functions
- Regulatory reporting requirements
- Financial impact if lost/corrupted
- Recoverability difficulty
- Time sensitivity

**Common Critical Data:**
- Customer account data
- Transaction records
- Securities positions
- Collateral information
- Risk calculations
- Regulatory reports
- Core system configurations

#### Critical Data Standards

**Confidentiality:**
- Encryption at rest and in transit
- Access controls based on least privilege
- Data classification and labeling
- Data loss prevention (DLP)

**Integrity:**
- Data validation and reconciliation
- Change tracking and audit trails
- Regular integrity checks
- Checksums and hashing

**Availability:**
- Real-time or near-real-time replication
- Geographic redundancy
- RPO aligned with critical function tolerance
- Regular backup testing

#### Data Lifecycle Management

**Creation:**
- Data quality standards
- Validation rules
- Source documentation

**Storage:**
- Secure storage systems
- Encryption requirements
- Access controls
- Retention requirements

**Use:**
- Access logging
- Data masking for non-production
- Authorized use policies

**Archival:**
- Long-term retention requirements
- Accessible archive format
- Periodic verification

**Destruction:**
- Secure deletion procedures
- Regulatory retention compliance
- Destruction certification

#### Practical Example
```
Private Bank Critical Data Inventory:

Critical Data Category 1: Client Account Data
Classification: Critical - Highly Confidential
- Data elements: Client names, addresses, account numbers, balances
- Systems: Core banking system, CRM
- Criticality: Required for all banking operations
- RPO: 0 minutes (real-time replication)
- RTO: 4 hours

Protection Measures:
Confidentiality:
- Encryption: AES-256 at rest, TLS 1.3 in transit
- Access: Role-based, 2,500 users with varying access levels
- DLP: Prevents unauthorized transmission
- Monitoring: All access logged and monitored

Integrity:
- Daily reconciliation with general ledger
- Audit trail of all changes
- Quarterly data quality assessments
- Automated validation rules

Availability:
- Synchronous replication to secondary data center
- Hourly backups to separate system
- Daily backup to offline storage (ransomware protection)
- Weekly restore testing

Compliance:
- Retention: Account opening documents 10 years
- Destruction: Secure deletion after retention period
- Regulatory: FINMA, data protection laws

Critical Data Category 2: Trading Data
Classification: Critical - Confidential
- Data elements: Orders, executions, positions, P&L
- Systems: Trading platform, risk system
- Criticality: Required for trading operations and risk management
- RPO: 0 minutes
- RTO: 2 hours

Protection Measures:
- Synchronous replication
- Real-time data validation
- Immutable audit log
- Encryption standard per above

Critical Data Category 3: Regulatory Reporting Data
Classification: Critical - Confidential
- Data elements: Capital calculations, liquidity reports, large exposures
- Systems: Regulatory reporting platform
- Criticality: Regulatory compliance
- RPO: 24 hours
- RTO: 24 hours (reporting deadlines)

Protection Measures:
- Daily backups
- Version control
- Regulatory audit trail
- 10-year retention

Data Governance:
- Data Owner: CFO (Client Data), CRO (Risk Data), Head of Compliance (Regulatory)
- Data Stewards: Appointed for each critical data category
- Quarterly data governance committee meetings
- Annual critical data review and classification update

Metrics:
- Data quality score: Target >98% (Actual: 98.5%) ✓
- Backup success rate: Target >99% (Actual: 99.8%) ✓
- Restore test success: Target 100% (Actual: 100%) ✓
- Access violations: Target 0 (Actual: 0) ✓
```

---

## PART 5: OUTSOURCING REQUIREMENTS

### 9. Outsourcing Governance (Circular 2018/03)

#### Scope of Application

**Outsourcing Defined:**
Assignment of activities or processes to an external service provider that would otherwise be performed by the institution itself.

**Material Outsourcing:**
Outsourcing that could have significant impact on:
- Business continuity
- Risk profile
- Compliance obligations
- Financial condition

#### Pre-Outsourcing Assessment

**Risk Assessment Required:**
- Strategic risk (alignment with business strategy)
- Operational risk (service provider capability)
- Compliance risk (regulatory requirements)
- Concentration risk (dependency on provider)
- Country risk (if offshore)
- Reputational risk

**Feasibility Analysis:**
- Market availability
- Cost-benefit analysis
- Alternative providers
- Exit strategy

**Board Approval Required for:**
- Material outsourcing arrangements
- Outsourcing of control functions
- Outsourcing to jurisdictions with material country risk

#### Outsourcing Contract Requirements

**Essential Contract Terms:**

1. **Service Levels:**
   - Detailed service level agreements (SLAs)
   - Performance metrics
   - Reporting requirements
   - Penalties for non-performance

2. **Control and Audit Rights:**
   - Right to audit service provider
   - Right for FINMA to audit
   - Access to records and facilities
   - Information rights

3. **Data Protection:**
   - Data security requirements
   - Confidentiality obligations
   - Data location and processing
   - Compliance with data protection laws

4. **Business Continuity:**
   - Service provider BCP requirements
   - Disaster recovery capabilities
   - Testing requirements

5. **Termination and Exit:**
   - Termination rights (for cause, convenience)
   - Notice periods
   - Transition assistance
   - Data return/destruction

6. **Liability:**
   - Liability caps and exclusions
   - Insurance requirements
   - Indemnification

7. **Sub-Outsourcing:**
   - Approval required for sub-contractors
   - Same standards apply
   - Bank's rights preserved

#### Ongoing Oversight

**Monitoring Requirements:**
- Regular review of service provider performance
- SLA compliance reporting
- Risk assessments (annual minimum)
- Financial stability of provider
- Escalation of issues

**Audit Requirements:**
- Annual review of material outsourcing
- Periodic audits of service provider
- Review of provider's audit reports (e.g., SOC 2)
- Testing of provider's BCP

**Reporting to Board:**
- Annual outsourcing report
- Material changes to outsourcing arrangements
- Significant incidents or issues
- Compliance with outsourcing framework

#### Practical Example
```
Commercial Bank Cloud Outsourcing - Risk Assessment & Management:

Outsourced Service: Core Banking System to Cloud Service Provider

Materiality Assessment:
Service: Core banking application hosting
Criticality: HIGH - Critical function (customer accounts, transactions)
Financial Impact: Medium - 15% of IT budget
Dependency: High - No immediate alternative
Data Sensitivity: High - Critical and confidential customer data
Assessment: MATERIAL OUTSOURCING - Board approval required ✓

Risk Assessment:

Operational Risk: MEDIUM
- Provider: Tier 1 cloud provider (AWS/Azure/Google)
- Track record: Strong
- Certifications: ISO 27001, SOC 2 Type II
- Mitigation: Detailed SLAs, multi-region deployment

Compliance Risk: MEDIUM
- Data location: Swiss data centers
- FINMA audit rights: Confirmed in contract
- Data protection: GDPR/Swiss DPA compliant
- Mitigation: Legal review, regulatory notification

Concentration Risk: MEDIUM-HIGH
- Dependency on single cloud provider
- Some applications already with same provider
- Mitigation: Avoid vendor lock-in architecture, maintain exit capability

Country Risk: LOW
- Data in Switzerland
- Provider subject to Swiss law for data processing
- Mitigation: Contractual data residency requirements

Exit Strategy:
- Data portability: Standard formats, regular exports
- Alternative providers: Identified two alternatives
- Transition period: 12 months
- Estimated cost: CHF 2 million
- Feasibility: Confirmed

Contract Terms (Key Provisions):

Service Levels:
- Availability: 99.95% (max 4.4 hours downtime/year)
- Performance: <500ms response time for 95th percentile
- Support: 24/7 with <15 min P1 response time
- Penalties: Service credits for SLA breaches

Audit and Control Rights:
- Bank audit right: Quarterly if desired
- FINMA audit right: Contractually confirmed
- Provider audit reports: SOC 2 Type II annually
- Access: Read access to logs, configurations

Data Protection:
- Data location: Swiss data centers only
- Encryption: At rest (AES-256) and in transit (TLS 1.3)
- Data processing: Only per bank instructions
- Subprocessors: Require bank approval

Business Continuity:
- Provider BCP: Certified and tested
- Data replication: Real-time to secondary region
- Disaster recovery: RTO 4 hours, RPO 0 minutes
- Testing: Annual DR test required

Termination and Exit:
- Termination for cause: Immediate with 30 days to transition
- Termination for convenience: 12 months notice
- Transition assistance: 12 months included
- Data return: All data in standard formats within 30 days

Ongoing Oversight:

Monthly:
- SLA performance dashboard
- Incident report review
- Capacity and performance trending

Quarterly:
- Provider performance review meeting
- Risk assessment update
- Review of provider's security incidents

Annually:
- Comprehensive risk assessment
- Provider financial stability review
- Contract compliance audit
- Review of provider SOC 2 report
- BCP/DR testing with provider

Board Reporting:
- Quarterly: Performance summary, significant incidents
- Annually: Comprehensive outsourcing risk report
- Ad-hoc: Material incidents or changes

Approval Trail:
- Risk assessment: ✓ CRO approved
- Contract review: ✓ Legal approved
- Budget: ✓ CFO approved
- Material outsourcing: ✓ Board approved [Date]
- FINMA notification: ✓ Submitted [Date]
```

---

## Implementation Guidance

### Step 1: Establish Governance Framework
1. Define operational risk appetite and framework
2. Establish operational resilience governance
3. Appoint responsible functions (operational risk, ICT risk, business continuity)
4. Obtain Board approval for framework

### Step 2: Identify Critical Functions and Data
1. Conduct critical function analysis
2. Determine tolerance for disruption (RTO, RPO)
3. Identify critical data supporting each function
4. Document and obtain Board approval

### Step 3: Assess Current Resilience
1. Conduct operational risk assessment (RCSA)
2. Perform gap analysis against tolerance for disruption
3. Test critical function recovery capabilities
4. Assess ICT and cyber security controls

### Step 4: Develop and Implement Plans
1. Enhance business continuity and disaster recovery plans
2. Implement cyber security improvements
3. Establish critical data protection measures
4. Develop or enhance incident response capabilities

### Step 5: Testing and Validation
1. Conduct component and end-to-end testing
2. Test incident response procedures
3. Perform penetration testing and vulnerability assessments
4. Document results and remediate gaps

### Step 6: Monitoring and Continuous Improvement
1. Monitor key risk indicators
2. Track and analyze incidents
3. Regular resilience testing
4. Update frameworks based on lessons learned and emerging threats

---

## Common Pitfalls and Best Practices

### Common Pitfalls

❌ **Inadequate Testing**
- Testing only components, not end-to-end resilience
- Unrealistic test scenarios
- Insufficient documentation of test results

❌ **Overly Optimistic RTOs**
- RTO not validated through testing
- Dependencies not fully understood
- Insufficient consideration of realistic recovery challenges

❌ **Weak Cyber Security**
- Insufficient investment in detection and response capabilities
- Over-reliance on preventive controls
- Inadequate security awareness training

❌ **Poor Critical Data Management**
- Critical data not identified
- Inadequate protection (encryption, access controls)
- RPO not aligned with business requirements

❌ **Inadequate Outsourcing Oversight**
- "Set and forget" approach to outsourcing
- Insufficient monitoring of service providers
- Weak contract terms (audit rights, exit provisions)

### Best Practices

✅ **Robust Resilience Testing**
- Realistic scenarios including severe stress
- End-to-end testing involving all stakeholders
- Independent validation of test results
- Continuous improvement based on lessons learned

✅ **Proactive Cyber Security**
- Defense-in-depth approach
- Investment in detection and response (not just prevention)
- Regular threat intelligence and security testing
- Security awareness culture

✅ **Strong Data Governance**
- Clear data ownership and accountability
- Regular data quality assessments
- Encryption and access controls for all critical data
- Regular backup testing

✅ **Active Outsourcing Management**
- Regular provider performance reviews
- Annual comprehensive risk assessments
- Testing of provider's BCP/DR capabilities
- Maintaining viable exit strategies

---

## Key Compliance Metrics

### Operational Resilience Metrics
- % of critical functions with Board-approved tolerance for disruption
- RTO/RPO compliance (actual recovery times in tests vs. targets)
- Resilience test completion rate
- Number of disruptions exceeding tolerance

### Operational Risk Metrics
- Number and severity of operational incidents
- Total operational losses
- Time to resolve incidents
- RCSA completion rate
- Control deficiencies identified and remediated

### ICT and Cyber Metrics
- System availability (uptime %)
- Number of cyber incidents by severity
- Mean time to detect (MTTD) cyber incidents
- Mean time to respond (MTTR) to cyber incidents
- Patch compliance rate
- Vulnerability remediation times

### Critical Data Metrics
- Data quality scores
- Backup success rates
- Restore test success rates
- Data breaches or losses
- Access control violations

### Outsourcing Metrics
- Number of material vs. non-material outsourcing arrangements
- SLA compliance rates
- Provider audit completion rate
- Number of provider-related incidents
- Provider risk assessment currency

---

## Citations and References

### Primary Sources
1. **FINMA Circular 2023/01 - Operational Risks and Resilience – Banks**
   - Available at: https://www.finma.ch/en/~/media/finma/dokumente/dokumentencenter/myfinma/rundschreiben/finma-rs-2023-01-20221207.pdf
   - Entry into force: 1 January 2024
   - Published: 13 December 2022

2. **FINMA Circular 2018/03 - Outsourcing - Banks and Insurance Companies**
   - Available at: https://www.finma.ch/en/documentation/circulars/

3. **FINMA Circular 2008/21 - Operational Risks Banks** (Historical reference)
   - Superseded by Circular 2023/01

### Legal Framework
4. **Banking Act (BA)** - SR 952.0
5. **Banking Ordinance (BO)** - SR 952.02
6. **Federal Data Protection Act (FADP)** - SR 235.1

### Basel Committee Standards
7. **Basel Committee - Principles for Operational Resilience** (March 2021)
   - Available at: https://www.bis.org/bcbs/publ/d516.htm

8. **Basel Committee - Principles for Sound Management of Operational Risk** (June 2011)
   - Available at: https://www.bis.org/publ/bcbs195.htm

9. **Basel Committee - Principles for the Sound Management of Operational Risk** (Revised February 2021)

### Industry Guidance
10. **Deloitte Switzerland - FINMA Circular 2023/1 Analysis**
    - Available at: https://www.deloitte.com/ch/en/services/risk-advisory/perspectives/finma-circular-on-operational-risk.html

11. **Infoguard - FINMA Operational Risks and Resilience Implementation Guide**
    - Available at: https://www.infoguard.ch/en/blog/finma-operational-risks-resilience-banks-ready-for-audit

12. **Escode - Spotlight on FINMA Circular 2023/1**
    - Available at: https://www.escode.com/resources/spotlight-on-the-finma-circular-20231-operational-risks-and-resilience/

13. **ISO/IEC 27001:2022** - Information Security Management
14. **NIST Cybersecurity Framework** - Best practice guidance

---

## Document Control

**Version**: 1.0
**Last Updated**: November 2024
**Next Review**: November 2025 (or upon FINMA guidance updates)
**Owner**: Chief Risk Officer
**Approved By**: Board Risk Committee

---

*This document is based on publicly available information about FINMA circulars and represents a summary for reference purposes. Financial institutions should consult the official FINMA circulars and seek professional advice for compliance implementation.*
