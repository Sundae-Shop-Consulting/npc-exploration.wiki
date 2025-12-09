# Fundraising Demo Org Setup

This guide explains how to create demo orgs with Fundraising configuration and sample data for exploring Nonprofit Cloud's Fundraising functionality.

## Overview

The Fundraising dataset demonstrates how nonprofits can track donations, manage campaigns, process pledges and recurring gifts, and recognize donors using Nonprofit Cloud's native fundraising objects. This includes managing one-time gifts, multi-year pledges, monthly recurring donations, corporate sponsorships, matching gifts, tribute gifts, and various donor recognition scenarios including soft credits.

## Demo Org Creation

### Baseline Org (Standard Configuration)

To create a basic scratch org with Fundraising features enabled:

```
cci org scratch dev fundraising --default --days 30
cci flow run dev_org
cci task run load_dataset --mapping datasets/fundraising/fundraising_mapping.yml --sql_path datasets/fundraising/fundraising_data.sql
```

This creates an org with:
- Fundraising features enabled (including Gift Entry Grid)
- All core NPC features enabled (Program Management, Grantmaking, Case Management, Group Membership)
- Person Accounts enabled
- Standard Fundraising objects available
- Sample fundraising data loaded

### Dataset Purpose

The fundraising dataset demonstrates fundraising operations for a medium-sized nonprofit organization. It shows how organizations track donations across multiple campaigns, manage different donor segments (major donors, board members, monthly sustainers, annual donors, corporate partners), process various gift types (cash, stock, in-kind), and handle complex scenarios like pledges, matching gifts, tribute gifts, and soft credits.

### Scenarios Included

The dataset includes seven distinct fundraising campaigns and initiatives:

1. **2024 Annual Gala** - Major event with table purchases, auction items, and event-driven giving (completed Nov 2024)

2. **2024 Year-End Appeal** - Direct mail and email campaign capturing year-end giving momentum (completed Dec 2024)

3. **2025 Spring Campaign** - Active email fundraising drive for program expansion (in progress)

4. **Sustainer Circle** - Ongoing monthly giving program with recurring donations via credit card and ACH

5. **Major Gifts Initiative 2025** - Cultivation and solicitation of five-figure+ commitments including multi-year pledges

6. **Corporate Partners Program** - Corporate sponsorships, matching gifts, and in-kind donations

7. **Memorial & Tribute Gifts** - Honor and memorial giving program

### Donor Personas

The dataset includes 102 individual donors plus 13 organizational accounts with varied giving patterns:

**Major Donors (10)** - Individuals capable of five-figure+ gifts, including:
- Multi-year pledge commitments
- Capital campaign leadership gifts
- Stock donations
- Foundation board members

**Board Members (8)** - Leadership donors who also serve governance roles, connected to their businesses through AccountContactRelation records

**Monthly Recurring Donors (25)** - Sustainers giving $25-$125/month through automated payment instruments

**Regular Annual Donors (30)** - Consistent year-over-year donors responding to appeals

**Sporadic/One-time Donors (29)** - Occasional donors responding to specific campaigns

**Corporate Partners (13)** - Foundations, corporations, and businesses providing:
- Major grants with multi-year installment schedules
- Corporate sponsorships
- Matching gift programs
- In-kind donations

### Included Objects

The dataset loads data into the following Nonprofit Cloud objects:

#### Core Donor Objects
- **Account** (Person Accounts and Business Accounts) - 102 individual donors + 13 organizations
- **Account Record Types** - Person Account and Business Account mappings
- **Contact** - 6 institutional contacts for foundation/corporate relationships
- **AccountContactRelation** - 3 relationships connecting board members to their companies

#### Campaign & Source Tracking
- **Campaign** - 7 fundraising campaigns with goals, dates, and statuses
- **OutreachSourceCode** - 7 specific source codes tracking response channels (email, direct mail, web, phone)

#### Gift Processing Objects
- **GiftBatch** - 1 open batch awaiting processing (Spring Gala event gifts)
- **GiftEntry** - 6 pending gift entries from event awaiting batch processing
- **PaymentInstrument** - 7 stored payment methods for recurring donors

#### Designations & Allocations
- **GiftDesignation** - 5 funds/programs donors can support (General Fund, Youth Education, Emergency Relief, Capital Campaign, Scholarships)
- **GiftDefaultDesignation** - 6 default allocation rules for campaigns and commitments

#### Commitments & Pledges
- **GiftCommitment** - 10 commitments including:
  - 3 major donor pledges (multi-year, quarterly installments)
  - 5 monthly recurring donation commitments
  - 1 foundation grant (3-year schedule)
  - 1 planned gift (bequest intention)
- **GiftCommitmentSchedule** - 8 schedules defining payment timing and amounts
- **GiftCmtChangeAttrLog** - 2 change records tracking donor upgrades/modifications

#### Transactions
- **GiftTransaction** - 23 donation records including:
  - Event gifts (gala table purchases, sponsorships, auction items)
  - Year-end appeal responses
  - Pledge installment payments (paid and unpaid)
  - Monthly recurring transactions
  - Foundation grant installments
  - Stock gifts
  - In-kind donations
  - Matching gift pairs (employee + employer)
- **GiftTransactionDesignation** - 15 allocation records showing how gifts split across funds
- **GiftRefund** - 1 refund record (duplicate payment correction)

#### Recognition & Attribution
- **GiftSoftCredit** - 4 soft credit records recognizing:
  - Board member solicitors who brought in major gifts
  - Foundation contacts who influenced grants
  - Corporate contacts credited for company donations
  - Household member recognition (spouse soft credits)
- **GiftTribute** - 4 memorial and honorary gift dedications

#### Pipeline Management
- **Opportunity** - 6 major gift prospects including:
  - Closed won opportunities (realized major gifts)
  - Active pipeline (proposals, negotiations)
  - Corporate sponsorship opportunities
  - Foundation grant proposals

#### Stewardship Tasks
- **Task** - 7 open fundraising tasks including:
  - Gift batch processing reminders
  - Donor stewardship follow-ups
  - Thank you letter generation
  - Grant reporting deadlines
  - Payment instrument updates

### Data Relationships

The dataset demonstrates proper object relationships:
- Person Accounts and Business Accounts with appropriate record types
- Contacts related to Business Accounts for institutional giving
- AccountContactRelation linking board members to their companies
- Campaigns with nested OutreachSourceCodes for attribution tracking
- Gift Commitments linked to Opportunities for major gift pipeline
- Gift Commitment Schedules defining payment timing for commitments
- Gift Transactions connected to Commitments, Schedules, Campaigns, Source Codes, and Payment Instruments
- Gift Transaction Designations allocating gifts across multiple funds
- Gift Soft Credits recognizing contributors beyond the direct donor
- Gift Tributes honoring or memorializing individuals
- Gift Default Designations establishing allocation rules for campaigns and commitments

### Temporal Coverage

The dataset includes:
- **Historical data:** Completed campaigns and gifts from late 2024 (November-December)
- **Current data:** Active campaigns and recent transactions (January-March 2025)
- **Future data:** Scheduled pledge payments and recurring gift transactions extending into 2025-2029

This allows exploration of reporting across time periods, campaign cycles, and commitment fulfillment tracking.

_This documentation was generated by AI and edited by one or more humans. If you spot any errors, please post them to the project [[Issues](https://github.com/Sundae-Shop-Consulting/npc-exploration/issues)](https://github.com/Sundae-Shop-Consulting/npc-exploration/issues)!_