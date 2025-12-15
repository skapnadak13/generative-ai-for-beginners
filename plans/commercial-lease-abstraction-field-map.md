# Commercial Lease Abstraction Field Map

## Overview

This field map provides a comprehensive template for abstracting commercial leases into a 1-2 page summary document. Each section includes primary fields and detailed sub-fields for capturing complete lease information.

---

## 1. ADDRESS - Property Identification

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Street Address** | Primary street address | Text | 123 Main Street |
| **Suite/Unit Number** | Specific unit identifier | Text | Suite 400 |
| **Floor(s)** | Floor level(s) occupied | Text | 4th Floor |
| **Building Name** | Official building name | Text | One Commerce Plaza |
| **City** | City name | Text | New York |
| **State** | State abbreviation | Text | NY |
| **ZIP Code** | Postal code | Text | 10001 |
| **County** | County name | Text | New York County |
| **Property Type** | Office/Retail/Industrial/Mixed | Text | Office |
| **Parcel/Tax ID** | Tax assessor parcel number | Text | 123-456-789 |

---

## 2. RSF/UNITS - Space Measurements

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Rentable Square Feet (RSF)** | Total rentable area | Number | 15,000 |
| **Usable Square Feet (USF)** | Actual usable space | Number | 13,500 |
| **Load Factor** | RSF to USF ratio | Percentage | 11.1% |
| **Common Area Factor** | Shared space allocation | Percentage | 15% |
| **Number of Units** | Unit count if applicable | Number | 1 |
| **Measurement Standard** | BOMA/REBNY/Other | Text | BOMA 2017 |
| **Pro Rata Share** | Tenant's building share | Percentage | 5.25% |
| **Building Total RSF** | Total building size | Number | 285,714 |
| **Parking Spaces** | Allocated parking count | Number | 25 |
| **Parking Ratio** | Spaces per 1,000 RSF | Ratio | 1.67:1,000 |

---

## 3. BASE RENT - Rent Structure

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Initial Annual Base Rent** | Total first-year rent | Currency | $450,000 |
| **Initial Monthly Base Rent** | Monthly payment amount | Currency | $37,500 |
| **Initial Rent PSF (Annual)** | Per SF annual rate | Currency | $30.00 |
| **Initial Rent PSF (Monthly)** | Per SF monthly rate | Currency | $2.50 |
| **Free Rent Period** | Months of free rent | Text | Months 1-3 |
| **Free Rent Value** | Dollar value of free rent | Currency | $112,500 |
| **Abated Rent Details** | Partial rent abatements | Text | 50% abatement months 4-6 |
| **Effective Rent PSF** | Rent accounting for concessions | Currency | $27.50 |
| **Rent Payment Due Date** | Day of month rent is due | Number | 1st |
| **Late Fee** | Penalty for late payment | Text | 5% after 10 days |
| **Security Deposit** | Deposit amount required | Currency | $75,000 |
| **Letter of Credit** | LOC amount if applicable | Currency | $150,000 |

### Rent Schedule Table

| Year | Annual Rent | Monthly Rent | Rent PSF |
|------|-------------|--------------|----------|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |
| 9 | | | |
| 10 | | | |

---

## 4. ESCALATION - Rent Increases

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Escalation Type** | Fixed/CPI/Percentage/Market | Text | Fixed |
| **Fixed Increase Amount** | Dollar increase per year | Currency | $0.50 PSF |
| **Fixed Increase Percentage** | Percentage increase | Percentage | 3% |
| **Escalation Frequency** | Annual/Biennial/Other | Text | Annual |
| **Escalation Effective Date** | When increases occur | Date | Each January 1 |
| **CPI Index Reference** | Specific CPI index used | Text | CPI-U, All Urban Consumers |
| **CPI Base Month/Year** | CPI baseline period | Text | January 2024 |
| **CPI Cap** | Maximum CPI increase | Percentage | 4% |
| **CPI Floor** | Minimum CPI increase | Percentage | 2% |
| **Operating Expense Base Year** | Base year for CAM | Year | 2024 |
| **Operating Expense Stop** | Expense cap per SF | Currency | $12.00 PSF |
| **Tax Base Year** | Base year for taxes | Year | 2024 |
| **Tax Stop** | Tax expense cap | Currency | $8.00 PSF |
| **Expense Pass-Through Type** | Net/Modified Gross/Triple Net | Text | Triple Net (NNN) |
| **CAM Reconciliation** | Annual/Quarterly | Text | Annual |
| **Administrative Fee** | Management fee on pass-throughs | Percentage | 5% |

---

## 5. TERM - Lease Duration

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Lease Execution Date** | Date lease was signed | Date | 01/15/2024 |
| **Lease Commencement Date** | When lease begins | Date | 03/01/2024 |
| **Rent Commencement Date** | When rent payments begin | Date | 06/01/2024 |
| **Initial Term Length** | Primary lease duration | Text | 10 years |
| **Initial Term (Months)** | Term in months | Number | 120 |
| **Early Access Date** | Pre-commencement access | Date | 02/01/2024 |
| **Fixturing Period** | Buildout time allowed | Text | 60 days |
| **Beneficial Occupancy Date** | When tenant can occupy | Date | 05/01/2024 |
| **Delivery Condition** | Shell/Turnkey/As-Is | Text | Vanilla Shell |
| **Tenant Improvement Allowance** | TI dollar amount | Currency | $750,000 |
| **TI Allowance PSF** | TI per square foot | Currency | $50.00 |
| **Landlord Work Description** | Work LL will complete | Text | See Exhibit B |
| **Holdover Rent Rate** | Rent during holdover | Percentage | 150% of last rent |
| **Holdover Status** | Month-to-month/Tenancy at will | Text | Month-to-month |

---

## 6. OPTIONS - Tenant Rights

### 6.1 Renewal Options

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Number of Renewal Options** | Count of renewal rights | Number | 2 |
| **Renewal Term Length** | Duration of each renewal | Text | 5 years each |
| **Renewal Notice Period** | Required advance notice | Text | 12 months |
| **Renewal Rent Basis** | Fair Market/Fixed/CPI | Text | Fair Market Value |
| **Renewal Rent Cap** | Maximum renewal rent | Percentage | 105% of prior rent |
| **Renewal Rent Floor** | Minimum renewal rent | Percentage | 100% of prior rent |

### 6.2 Expansion Options

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Right of First Offer (ROFO)** | ROFO for adjacent space | Yes/No | Yes |
| **Right of First Refusal (ROFR)** | ROFR for adjacent space | Yes/No | No |
| **Expansion Space Location** | Specific expansion space | Text | Suite 500 |
| **Expansion Notice Period** | Response time required | Text | 30 days |
| **Expansion Rent Terms** | Rent for expansion space | Text | Then-current market rate |

### 6.3 Termination/Contraction Options

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Early Termination Right** | Can tenant terminate early | Yes/No | Yes |
| **Termination Effective Date** | Earliest termination date | Date | 03/01/2029 |
| **Termination Notice Period** | Required notice | Text | 12 months |
| **Termination Fee** | Penalty for early termination | Currency | $225,000 |
| **Contraction Right** | Can tenant reduce space | Yes/No | No |
| **Contraction Details** | Terms of contraction | Text | N/A |

### 6.4 Other Options

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Purchase Option** | Right to purchase property | Yes/No | No |
| **Signage Rights** | Building/Monument signage | Text | Suite entry signage only |
| **Assignment Rights** | Can assign lease | Text | With LL consent |
| **Subletting Rights** | Can sublet space | Text | With LL consent |
| **Profit Sharing** | Sublet profit split | Percentage | 50/50 after costs |

---

## 7. EXPIRATION - End of Lease

| Field Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| **Lease Expiration Date** | Final day of lease term | Date | 02/28/2034 |
| **Days Until Expiration** | Calculated field | Number | 3,650 |
| **Final Rent Payment Date** | Last rent due date | Date | 02/01/2034 |
| **Non-Renewal Notice Deadline** | If not renewing, notify by | Date | 02/28/2033 |
| **Surrender Notice Period** | Required move-out notice | Text | 30 days |
| **Restoration Requirements** | Tenant restoration duties | Text | Remove all alterations |
| **Removal Exceptions** | Items that can remain | Text | Standard office improvements |
| **Security Deposit Return** | Timeline for deposit return | Text | 30 days after surrender |
| **Post-Expiration Obligations** | Continuing obligations | Text | Indemnification survives 2 years |

---

## Abstraction Summary Template (1-Page Format)

```
================================================================================
                        COMMERCIAL LEASE ABSTRACT
================================================================================

PROPERTY: ______________________________________________________________________
          [Building Name]
          [Street Address, Suite #]
          [City, State ZIP]

--------------------------------------------------------------------------------
PARTIES
--------------------------------------------------------------------------------
  Landlord:  ___________________________________________________________________
  Tenant:    ___________________________________________________________________

--------------------------------------------------------------------------------
PREMISES
--------------------------------------------------------------------------------
  RSF: _____________ | USF: _____________ | Floor(s): _____________
  Pro Rata Share: _____________%

--------------------------------------------------------------------------------
TERM
--------------------------------------------------------------------------------
  Commencement:        ____________________
  Rent Commencement:   ____________________
  Expiration:          ____________________
  Initial Term Length: ____________________

--------------------------------------------------------------------------------
BASE RENT
--------------------------------------------------------------------------------
  Initial Annual:      $____________________
  Initial Monthly:     $____________________
  Initial PSF:         $____________________
  Free Rent Period:    ____________________

--------------------------------------------------------------------------------
ESCALATIONS
--------------------------------------------------------------------------------
  Type:                ____________________
  Rate/Amount:         ____________________
  Frequency:           ____________________
  OpEx Base Year:      _____________ | Tax Base Year: _____________

--------------------------------------------------------------------------------
OPTIONS
--------------------------------------------------------------------------------
  Renewal:             ________________________________________________
  Expansion:           ________________________________________________
  Termination:         ________________________________________________

--------------------------------------------------------------------------------
KEY DATES
--------------------------------------------------------------------------------
  [ ] ____________________: ________________________________________________
  [ ] ____________________: ________________________________________________
  [ ] ____________________: ________________________________________________
  [ ] ____________________: ________________________________________________

--------------------------------------------------------------------------------
NOTES
--------------------------------------------------------------------------------
  ____________________________________________________________________________
  ____________________________________________________________________________
  ____________________________________________________________________________

================================================================================
PREPARED BY: _________________________ | DATE: _________________________
================================================================================
```

---

## Usage Notes

### Field Classification

- **Required Fields**: Primary fields in bold are essential and should always be captured
- **Optional Fields**: Secondary fields are captured when available in the lease document
- **Calculated Fields**: Some fields (e.g., Days Until Expiration, Effective Rent PSF) can be calculated from other values

### Best Practices

1. **Document References**: Always note specific exhibit/section references for complex provisions
2. **Ambiguity Flags**: Mark any fields with unclear or conflicting information for legal review
3. **Version Control**: Include abstraction date and preparer name for audit trail
4. **Consistency**: Use consistent date formats (MM/DD/YYYY) and currency formats throughout
5. **Verification**: Cross-check calculated fields (e.g., PSF rates) against stated figures

### Common Abbreviations

| Abbreviation | Meaning |
|--------------|---------|
| RSF | Rentable Square Feet |
| USF | Usable Square Feet |
| PSF | Per Square Foot |
| CAM | Common Area Maintenance |
| NNN | Triple Net |
| TI | Tenant Improvements |
| LL | Landlord |
| ROFO | Right of First Offer |
| ROFR | Right of First Refusal |
| LOC | Letter of Credit |
| BOMA | Building Owners and Managers Association |

---

## Document Version

- **Version**: 1.0
- **Created**: December 2024
- **Purpose**: Manual lease abstraction template for commercial real estate
