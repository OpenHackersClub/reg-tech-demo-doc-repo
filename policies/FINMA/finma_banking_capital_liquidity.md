# FINMA Policy: Banking Capital & Liquidity Requirements

## Overview

This document summarizes FINMA's supervisory practice regarding capital adequacy, capital buffers, leverage ratios, and liquidity requirements for banks and securities dealers in Switzerland, implementing Basel III standards.

---

## Primary Circulars Covered

### Circular 2013/01 - Eligible Equity Capital – Banks
- **Status**: In force, subject to periodic amendments
- **Scope**: Banks, securities dealers, parent companies of financial groups
- **Purpose**: Defines composition and eligibility criteria for regulatory capital

### Circular 2011/02 - Capital Buffer and Capital Planning – Banks
- **Status**: In force, implementing Basel III capital conservation and countercyclical buffers
- **Scope**: All banks and securities dealers
- **Purpose**: Ensures adequate capital buffers and forward-looking capital planning

### Circular 2015/02 - Liquidity Risks – Banks
- **Status**: In force since 1 January 2015, amended to include NSFR (1 July 2021)
- **Scope**: All banks and securities dealers
- **Purpose**: Implements Liquidity Coverage Ratio (LCR) and Net Stable Funding Ratio (NSFR)

### Circular 2015/03 - Leverage Ratio
- **Status**: In force
- **Scope**: Banks, securities dealers, financial groups
- **Purpose**: Implements Basel III leverage ratio framework as backstop measure

---

## Key Requirements and Guidelines

## PART 1: CAPITAL ADEQUACY

### 1. Capital Structure and Composition

#### Three-Tier Capital Framework

**Common Equity Tier 1 (CET1)**
- Highest quality capital
- Available to absorb losses on a going-concern basis
- Components:
  - Common shares issued by the bank
  - Stock surplus (share premium)
  - Retained earnings
  - Accumulated other comprehensive income
  - Common shares issued by consolidated subsidiaries

**Additional Tier 1 (AT1)**
- Instruments that can absorb losses when bank remains a going concern
- Requirements:
  - Perpetual instruments
  - Fully paid-in
  - Subordinated
  - No step-ups or incentives to redeem
  - Subject to write-down or conversion to equity upon trigger event

**Tier 2 Capital**
- Instruments that absorb losses in gone-concern scenarios
- Components:
  - Subordinated debt instruments
  - Certain loan loss provisions
  - Instruments issued by consolidated subsidiaries

#### Capital Deductions
Must be deducted from appropriate capital tier:
- Goodwill and other intangibles
- Deferred tax assets relying on future profitability
- Treasury shares
- Reciprocal cross-holdings in financial institutions
- Significant investments in financial entities (>10% threshold)

#### Practical Example
```
Swiss Regional Bank Capital Calculation:

Common Equity Tier 1:
+ Share capital                          CHF 100 million
+ Share premium                          CHF  50 million
+ Retained earnings                      CHF 450 million
+ Accumulated OCI                        CHF  20 million
- Goodwill                              (CHF  30 million)
- Intangible assets                     (CHF  15 million)
- Deferred tax assets                   (CHF  10 million)
= CET1 Capital                           CHF 565 million

Additional Tier 1:
+ AT1 instruments issued                 CHF  75 million
= Total Tier 1 Capital                   CHF 640 million

Tier 2:
+ Subordinated debt                      CHF  60 million
+ Eligible loan loss provisions          CHF  15 million
= Total Capital                          CHF 715 million

Risk-Weighted Assets:                    CHF 4,500 million

Capital Ratios:
- CET1 Ratio: 565 / 4,500 = 12.6%
- Tier 1 Ratio: 640 / 4,500 = 14.2%
- Total Capital Ratio: 715 / 4,500 = 15.9%
```

### 2. Minimum Capital Requirements

#### Standard Requirements (Non-Systemically Important Banks)

**Pillar 1 Minimum:**
- CET1: 4.5% of risk-weighted assets
- Tier 1: 6.0% of risk-weighted assets
- Total Capital: 8.0% of risk-weighted assets

**Capital Conservation Buffer:**
- Additional 2.5% CET1
- Creates total CET1 requirement of 7.0%

**Countercyclical Buffer:**
- 0% to 2.5% CET1 (varies based on FINMA assessment)
- Applied to domestic exposures during credit expansion

**Total Minimum (including buffers):**
- CET1: 7.0% + countercyclical buffer
- Tier 1: 8.5% + countercyclical buffer
- Total Capital: 10.5% + countercyclical buffer

#### Enhanced Requirements (Systemically Important Banks)

**Category 1 Banks (G-SIBs):**
- Base requirement: 10.5%
- Progressive buffer: 1.0% to 3.5% (based on systemic importance)
- Total requirement: 11.5% to 14.0% CET1

**Category 2 Banks:**
- Enhanced requirements apply based on domestic systemic importance

#### Practical Example
```
Capital Requirement Comparison:

Small Regional Bank (Category 4):
Minimum CET1: 7.0%
Countercyclical buffer: 0.5%
Total CET1 requirement: 7.5%
Actual CET1: 12.6%
Excess buffer: 5.1 percentage points

Large Universal Bank - G-SIB (Category 1):
Base CET1: 10.5%
Progressive buffer: 3.5%
Countercyclical buffer: 0.5%
Total CET1 requirement: 14.5%
Actual CET1: 15.2%
Excess buffer: 0.7 percentage points
```

### 3. Capital Planning

#### Capital Adequacy Assessment Process (CAAP)

**Forward-Looking Capital Planning**
Banks must maintain a capital plan covering at minimum:
- 3-year planning horizon
- Base case scenario aligned with business strategy
- Adverse scenarios testing resilience
- Capital actions to maintain adequacy under stress

**Key Components:**

1. **Business Strategy Alignment**
   - Capital needs for planned business growth
   - Impact of strategic initiatives (M&A, new products, geographic expansion)
   - Dividend and distribution policies

2. **Stress Testing**
   - Severe but plausible scenarios
   - Economic downturn impacts
   - Market shocks
   - Operational risk events
   - Combination scenarios

3. **Capital Actions**
   - Triggers for capital actions
   - Available sources of capital (retained earnings, equity issuance, AT1)
   - Timeframe for capital restoration
   - Contingency plans

#### Practical Example
```
Medium-Sized Bank Capital Plan (2025-2027):

Base Case Scenario:
                        2025    2026    2027
RWA Growth              +5%     +4%     +4%
Net Income (CHF m)      120     128     135
Dividend Payout         50%     50%     50%
CET1 Ratio             13.2%   13.5%   13.8%

Adverse Scenario (Severe Recession):
                        2025    2026    2027
RWA Growth              +2%     -3%     +1%
Net Income (CHF m)       60      20      45
Credit Losses (CHF m)    80     120      90
Dividend Payout          0%      0%     25%
CET1 Ratio             11.8%   10.2%   10.5%

Capital Actions under Adverse Scenario:
- 2025: Suspend dividend, reduce bonus pool
- 2026: Issue CHF 50m AT1 instruments
- 2027: Resume partial dividend, monitor recovery

Stress Test Results:
✓ Maintains CET1 above 10.5% minimum
✓ Returns to target capital ratios within 3 years
✓ No need for external capital injection
```

### 4. Leverage Ratio

#### Requirements

**Minimum Leverage Ratio:** 3.0%
- Tier 1 Capital / Total Exposure Measure
- Simple, non-risk-based backstop to risk-weighted requirements

**Systemically Important Banks:**
- Enhanced leverage ratio of 5.0% for Swiss G-SIBs

#### Total Exposure Measure Calculation

Includes:
- On-balance sheet exposures (excluding derivatives and SFTs)
- Derivative exposures (replacement cost + potential future exposure)
- Securities financing transactions (SFTs)
- Off-balance sheet items (credit conversion factors applied)

#### Practical Example
```
Private Bank Leverage Ratio Calculation:

Tier 1 Capital:                        CHF 350 million

Total Exposure Measure:
On-balance sheet items:                CHF 9,500 million
Derivative exposures:                  CHF   800 million
Securities financing:                  CHF   400 million
Off-balance sheet (50% CCF):          CHF   300 million
Total Exposure:                        CHF 11,000 million

Leverage Ratio: 350 / 11,000 = 3.18%

Status: ✓ Meets 3.0% minimum requirement
Buffer above minimum: 0.18 percentage points
```

---

## PART 2: LIQUIDITY REQUIREMENTS

### 5. Liquidity Coverage Ratio (LCR)

#### Objective
Ensure banks have sufficient high-quality liquid assets (HQLA) to survive a 30-day acute stress scenario.

**Minimum LCR:** 100%

**Formula:**
```
LCR = Stock of HQLA / Net Cash Outflows over 30 days ≥ 100%
```

#### High-Quality Liquid Assets (HQLA)

**Level 1 Assets (No haircut):**
- Cash and central bank reserves
- Sovereign debt (0% risk weight jurisdictions)
- Central bank debt

**Level 2A Assets (15% haircut):**
- Sovereign debt (20% risk weight)
- Corporate bonds (AA- or higher)
- Covered bonds (AA- or higher)

**Level 2B Assets (25-50% haircut):**
- RMBS (AA or higher) - 25% haircut
- Corporate bonds (A+ to BBB-) - 50% haircut
- Common equity shares (major stock indices) - 50% haircut

**Composition Limits:**
- Level 2 assets ≤ 40% of total HQLA
- Level 2B assets ≤ 15% of total HQLA

#### Cash Outflows (30-day scenario)

**Retail Deposits:**
- Stable deposits: 5% outflow rate
- Less stable deposits: 10% outflow rate

**Wholesale Funding:**
- Unsecured operational deposits: 25% outflow
- Unsecured non-operational deposits: 40-100% outflow
- Secured funding: varies by collateral and counterparty

**Derivatives and Other Obligations:**
- Derivative collateral calls: 100%
- Committed credit facilities: 10-100% depending on client type
- Contractual obligations: 100%

#### Cash Inflows (Capped at 75% of outflows)

- Maturing reverse repos: varies by counterparty
- Loans to financial institutions: 0-100% depending on maturity
- Other inflows from performing assets: varies

#### Practical Example
```
Cantonal Bank LCR Calculation:

High-Quality Liquid Assets:
Level 1:
- Cash at SNB                     CHF 1,200 million (100%)
- Swiss government bonds          CHF   800 million (100%)
Level 2A:
- Foreign AAA government bonds    CHF   400 million (85%)
- AA+ corporate bonds             CHF   200 million (85%)

HQLA Calculation:
Level 1: 1,200 + 800                    = CHF 2,000 million
Level 2A: (400 + 200) × 0.85           = CHF   510 million
Total HQLA                              = CHF 2,510 million

Level 2 Check: 510 / 2,510 = 20.3% ✓ (≤ 40%)

30-Day Net Cash Outflows:

Outflows:
- Retail deposits: CHF 15,000m × 7%     = CHF 1,050 million
- Wholesale deposits: CHF 5,000m × 45%  = CHF 2,250 million
- Committed facilities: CHF 2,000m × 30%= CHF   600 million
- Derivatives collateral                = CHF   150 million
- Other                                 = CHF    50 million
Total Outflows                          = CHF 4,100 million

Inflows (capped):
- Maturing loans                        = CHF   800 million
- Other inflows                         = CHF   250 million
Total Inflows (before cap)              = CHF 1,050 million
Cap at 75% of outflows: 4,100 × 0.75   = CHF 3,075 million
Capped Inflows                          = CHF 1,050 million ✓

Net Cash Outflows: 4,100 - 1,050        = CHF 3,050 million

LCR = 2,510 / 3,050 = 82.3%

Status: ✗ Below 100% requirement
Shortfall: CHF 540 million HQLA needed
```

### 6. Net Stable Funding Ratio (NSFR)

#### Objective
Ensure stable funding structure over one-year time horizon, reducing reliance on short-term wholesale funding.

**Minimum NSFR:** 100%

**Formula:**
```
NSFR = Available Stable Funding (ASF) / Required Stable Funding (RSF) ≥ 100%
```

#### Available Stable Funding (ASF)

**ASF Factors by Funding Source:**
- Capital: 100% ASF
- Retail deposits (< 1 year):
  - Stable: 95% ASF
  - Less stable: 90% ASF
- Wholesale funding (< 1 year):
  - Operational deposits: 50% ASF
  - Other: 0-50% ASF depending on type
- Liabilities > 1 year: 100% ASF

#### Required Stable Funding (RSF)

**RSF Factors by Asset Type:**
- Cash: 0% RSF
- Central bank reserves: 0% RSF
- Sovereign debt (< 1 year, 0% risk weight): 5% RSF
- Sovereign debt (≥ 1 year, 0% risk weight): 5% RSF
- High-quality corporate bonds: 15% RSF
- Loans to financial institutions (< 1 year): 15% RSF
- Mortgages: 65% RSF
- Corporate loans: 85% RSF
- Retail loans: 85% RSF
- Unencumbered equities: 85% RSF
- Other assets: 100% RSF

#### Practical Example
```
Commercial Bank NSFR Calculation:

Available Stable Funding:

Capital and long-term funding:
- Tier 1 and Tier 2 capital         CHF 1,200m × 100% = CHF 1,200m
- Long-term wholesale (> 1yr)       CHF 2,000m × 100% = CHF 2,000m

Retail deposits (< 1 year):
- Stable retail deposits            CHF 8,000m ×  95% = CHF 7,600m
- Less stable retail deposits       CHF 3,000m ×  90% = CHF 2,700m

Wholesale funding (< 1 year):
- Operational deposits              CHF 1,500m ×  50% = CHF   750m
- Other wholesale deposits          CHF 2,500m ×   0% = CHF     0m

Total ASF                                            = CHF 14,250m

Required Stable Funding:

Liquid assets:
- Cash and SNB reserves             CHF 1,000m ×   0% = CHF     0m
- Government bonds                  CHF 1,500m ×   5% = CHF    75m
- High-quality corp bonds           CHF   500m ×  15% = CHF    75m

Loans:
- Mortgages (residential)           CHF 9,000m ×  65% = CHF 5,850m
- Corporate loans                   CHF 4,000m ×  85% = CHF 3,400m
- Retail loans                      CHF 1,500m ×  85% = CHF 1,275m

Other:
- Interbank loans (< 1yr)          CHF   800m ×  15% = CHF   120m
- Fixed assets                      CHF   300m × 100% = CHF   300m
- Other assets                      CHF   200m × 100% = CHF   200m

Total RSF                                            = CHF 11,295m

NSFR = 14,250 / 11,295 = 126.2%

Status: ✓ Exceeds 100% requirement
Excess stable funding: CHF 2,955 million
```

### 7. Liquidity Risk Management

#### Governance and Strategy

**Board Responsibilities:**
- Approve liquidity risk appetite and limits
- Review liquidity risk reports quarterly
- Approve contingency funding plan annually

**ALCO (Asset-Liability Committee):**
- Monitor liquidity position against limits
- Review funding plan and diversification
- Oversee stress testing
- Approve pricing implications of liquidity costs

#### Liquidity Risk Appetite Framework

Key metrics to monitor:
- **LCR**: Minimum 100%, internal target typically 110-120%
- **NSFR**: Minimum 100%, internal target typically 105-110%
- **Concentration limits**: Maximum funding from single counterparty/product
- **Tenor mismatches**: Limits on cumulative funding gaps
- **Funding diversification**: Minimum number of funding sources

#### Practical Example
```
Asset Manager Bank Liquidity Risk Limits:

Primary Limits:
- LCR: Minimum 110% (regulatory: 100%)
  - Alert at 115%
  - Action required below 110%

- NSFR: Minimum 105% (regulatory: 100%)
  - Alert at 107%
  - Action required below 105%

Concentration Limits:
- Single depositor: Maximum 5% of total deposits
- Single funding product: Maximum 15% of wholesale funding
- Single currency: Minimum 80% in CHF or major currencies

Maturity Limits:
- 1-week gap: Maximum -5% of total assets
- 1-month gap: Maximum -10% of total assets
- 3-month gap: Maximum -15% of total assets

Current Status (Example):
Metric                  Limit    Actual   Status
LCR                     110%     125%     ✓ Green
NSFR                    105%     118%     ✓ Green
Largest depositor       5%       3.2%     ✓ Green
CHF concentration       80%      87%      ✓ Green
1-month gap            -10%     -7.5%     ✓ Green
```

### 8. Contingency Funding Plan (CFP)

#### Core Components

**1. Early Warning Indicators**
- Market-wide indicators: Credit spreads, interbank rates, equity indices
- Bank-specific indicators: Deposit outflows, funding costs, credit rating actions

**2. Stress Scenarios**
- Idiosyncratic stress (bank-specific)
- Systemic stress (market-wide)
- Combined stress

**3. Funding Sources under Stress**
- Ranking of available sources
- Estimated capacity and cost
- Prerequisites and lead times

**4. Roles and Responsibilities**
- Crisis management team composition
- Escalation procedures
- Decision-making authority

**5. Communication Plan**
- Internal communication
- Regulatory reporting
- External stakeholder communication

#### Practical Example
```
Savings Bank Contingency Funding Plan:

Early Warning Indicators:

Market-Wide (Yellow if 1 triggered, Red if 2+):
- 3-month LIBOR spread > 50bps
- Sovereign CDS > 100bps
- Swiss equity index down > 15% in 1 month

Bank-Specific (Yellow if 1 triggered, Red if 2+):
- Deposit outflows > 5% in 1 week
- LCR falls below 120%
- Credit rating negative watch
- Wholesale funding cost +100bps

Stress Scenarios:

Idiosyncratic Stress:
- Trigger: Negative media coverage, rating downgrade
- Assumption: 15% retail deposit outflow over 30 days
- Impact: CHF 1.2bn outflow
- Response: Liquidate Level 2A HQLA, reduce lending

Systemic Stress:
- Trigger: Major bank failure, credit crunch
- Assumption: 20% wholesale funding not renewed
- Impact: CHF 800m funding gap
- Response: Access SNB facilities, sell government bonds

Combined Stress:
- Both scenarios simultaneously
- Total funding need: CHF 2.0bn
- Response: All above + potential asset sales

Available Funding Sources (Priority Order):

1. Level 1 HQLA liquidation
   - Capacity: CHF 1,500m
   - Timeline: Same day
   - Cost: Minimal

2. Level 2A HQLA liquidation
   - Capacity: CHF 400m
   - Timeline: 1-2 days
   - Cost: Small spread loss

3. SNB liquidity facilities
   - Capacity: CHF 1,000m (estimated)
   - Timeline: 1-3 days
   - Cost: SNB policy rate + spread

4. Interbank market
   - Capacity: CHF 500m (stress scenarios limited)
   - Timeline: Same day to 1 week
   - Cost: Market rates + stress premium

5. Asset sales
   - Capacity: CHF 800m
   - Timeline: 1-4 weeks
   - Cost: Potentially significant

Crisis Management Team:
- Chair: CEO
- Members: CFO, CRO, Treasurer, Head of Legal, Head of Communications
- Frequency: Daily during stress
- Authority: Can execute CFP up to Board-approved limits
```

---

## Implementation Guidance

### Step 1: Assess Current Position
1. Calculate all capital ratios (CET1, Tier 1, Total Capital)
2. Determine applicable minimum requirements based on bank category
3. Calculate leverage ratio
4. Calculate LCR and NSFR
5. Identify gaps versus requirements and internal targets

### Step 2: Develop Capital and Funding Plan
1. Project capital and liquidity under base and stress scenarios
2. Identify capital and funding actions needed
3. Develop 3-year capital plan
4. Optimize capital structure (CET1 vs AT1 vs Tier 2)
5. Develop stable funding strategy to meet NSFR

### Step 3: Implement Monitoring and Governance
1. Establish capital and liquidity risk appetite
2. Create reporting framework (daily, weekly, monthly)
3. Define escalation procedures for limit breaches
4. Implement stress testing programs
5. Develop and test contingency funding plan

### Step 4: Systems and Data
1. Implement or enhance capital and liquidity calculation systems
2. Ensure data quality and reconciliation processes
3. Automate regulatory reporting where possible
4. Establish management information dashboards

---

## Common Pitfalls and Best Practices

### Common Pitfalls

❌ **Inadequate Capital Planning**
- Short-term focus, insufficient stress testing
- Unrealistic growth assumptions
- Inadequate consideration of capital distribution constraints

❌ **Poor HQLA Management**
- Insufficient diversification
- Over-reliance on Level 2B assets
- Inadequate haircuts or valuation adjustments

❌ **Concentration Risks**
- Over-reliance on single funding sources
- Maturity mismatches not adequately monitored
- Currency mismatches

❌ **Weak Governance**
- Inadequate board oversight
- Limited ALCO involvement
- Poor integration with business strategy

### Best Practices

✅ **Robust Capital Planning**
- Comprehensive stress testing including combination scenarios
- Conservative assumptions
- Clear capital actions tied to triggers
- Integration with business planning

✅ **Proactive Liquidity Management**
- Maintain LCR buffer above 110%
- Diversified funding sources
- Strong deposit franchise
- Active HQLA portfolio management

✅ **Strong Governance**
- Clear risk appetite framework
- Regular board reporting
- Effective ALCO oversight
- Well-tested contingency plans

✅ **Advanced Analytics**
- Granular cash flow analysis
- Behavioral models for deposits
- Scenario analysis capabilities
- Real-time monitoring tools

---

## Key Compliance Metrics

### Capital Metrics
- CET1, Tier 1, Total Capital ratios
- Leverage ratio
- Distance to regulatory minimums
- Capital plan execution (planned vs actual)
- Stress test results (minimum capital under stress)

### Liquidity Metrics
- LCR and NSFR
- Intraday liquidity position
- Funding concentration (Herfindahl index)
- Deposit stability (outflow rates)
- Wholesale funding rollover rates
- Liquidity stress test results

### Monitoring Frequency
- **Daily**: LCR, cash position, large transactions
- **Weekly**: Funding concentrations, maturity gaps
- **Monthly**: NSFR, capital ratios, stress testing
- **Quarterly**: Capital plan update, CFP review
- **Annually**: Comprehensive capital and liquidity review

---

## Citations and References

### Primary Sources
1. **FINMA Circular 2013/01 - Eligible Equity Capital – Banks**
   - Available at: https://www.finma.ch/en/documentation/circulars/

2. **FINMA Circular 2011/02 - Capital Buffer and Capital Planning – Banks**
   - Available at: https://www.finma.ch/en/documentation/circulars/

3. **FINMA Circular 2015/02 - Liquidity Risks – Banks**
   - Available at: https://www.finma.ch/en/documentation/circulars/
   - Last amended: 2021 (NSFR implementation)

4. **FINMA Circular 2015/03 - Leverage Ratio**
   - Available at: https://www.finma.ch/en/documentation/circulars/

### Legal Framework
5. **Capital Adequacy Ordinance (CAO)** - SR 952.03
6. **Liquidity Ordinance (LiqO)** - SR 952.06
7. **Banking Act (BA)** - SR 952.0

### Basel Committee Standards
8. **Basel III: A global regulatory framework for more resilient banks and banking systems** (2011, revised 2019)
   - Available at: https://www.bis.org/bcbs/basel3.htm

9. **Basel III: The Liquidity Coverage Ratio** (2013)
   - Available at: https://www.bis.org/publ/bcbs238.htm

10. **Basel III: The Net Stable Funding Ratio** (2014)
    - Available at: https://www.bis.org/bcbs/publ/d295.htm

### Industry Guidance
11. **KPMG Switzerland - Basel III Implementation Guide**
12. **PwC Switzerland - Capital and Liquidity Management**
13. **Basel Committee RCAP Assessment - Switzerland** (2017)
    - Available at: https://www.bis.org/bcbs/publ/d422.pdf

---

## Document Control

**Version**: 1.0
**Last Updated**: November 2024
**Next Review**: November 2025
**Owner**: Treasury & Capital Management
**Approved By**: ALCO and Board Risk Committee

---

*This document is based on publicly available information about FINMA circulars and represents a summary for reference purposes. Financial institutions should consult the official FINMA circulars and seek professional advice for compliance implementation.*
