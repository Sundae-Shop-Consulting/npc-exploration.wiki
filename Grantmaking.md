# Grantmaking Demo Org Setup

This guide explains how to create demo orgs with Grantmaking configuration and sample data for exploring Nonprofit Cloud's Grantmaking functionality.

## Overview

The Grantmaking dataset demonstrates how foundations and grantmaking organizations can manage the complete grant lifecycle in Nonprofit Cloud. This includes creating funding opportunities, receiving and reviewing applications, making award decisions, disbursing funds, tracking outcomes, and managing reporting requirements. The dataset covers multiple programs, review stages, award types, and outcome measurement approaches.

## Demo Org Creation

### Baseline Org (Standard Configuration)

To create a basic scratch org with Grantmaking features enabled:

```
cci org scratch dev grantmaking --default --days 30
cci flow run dev_org
cci task run load_dataset --mapping datasets/grantmaking/grantmaking_mapping.yml --sql_path datasets/grantmaking/grantmaking_data.sql
```

This creates an org with:
- Grantmaking features enabled
- All core NPC features enabled (Program Management, Fundraising, Case Management, Group Membership)
- Person Accounts enabled
- Standard Grantmaking objects available
- Sample grantmaking data loaded

## Data

### Dataset Purpose

The grantmaking dataset demonstrates grant management operations for a community foundation making grants across three program areas: Youth Education, Community Health, and Environmental Conservation. It shows how foundations can manage multiple funding opportunities, process applications through review stages, make award decisions, disburse funds, and track outcomes—covering the complete lifecycle from application to impact measurement.

### Dataset Overview

The dataset contains **155+ records** across **27 object types**, organized into these functional areas:

**Programs and Opportunities** (10 records)
- 3 grantmaking programs
- 3 application timelines  
- 4 funding opportunities

**Organizations and People** (19 records)
- 6 grantee organizations (Business Accounts)
- 6 individual applicants (Person Accounts)
- 6 staff contacts
- 1 regulatory authorization type

**Applications and Review** (35 records)
- 6 individual applications
- 5 application stage definitions
- 18 application reviews
- 4 application decisions

**Budgets** (36 records)
- 5 budgets
- 16 budget categories
- 15 budget category values

**Awards and Disbursements** (19 records)
- 3 funding awards
- 5 funding disbursements
- 7 budget allocations
- 4 funding award requirements

**Outcomes and Indicators** (35 records)
- 4 outcomes
- 11 outcome activities
- 6 units of measure
- 7 indicator definitions
- 10 indicator assignments
- 7 indicator performance periods

### Temporal Coverage

The dataset spans from **March 2024 through December 2025**, showing:
- **Historical**: Completed grant cycle from Spring 2024 (Green Valley restoration project)
- **Current**: Active applications in review (Fall 2024 education grants, recent health submissions)
- **Future**: Upcoming disbursements and outcome measurement periods through 2025

### Scenarios Included

The dataset includes three distinct grantmaking programs with different characteristics:

#### 1. Youth Education Excellence Program
**Focus**: K-12 STEM education and college access in underserved communities  
**Duration**: Jan 2024 - Dec 2026  
**Funding Opportunities**:
- STEM Education Innovation Grants ($25K-$150K)
- College Access & Success Grants ($50K-$200K)

**Sample Applications**:
- **Riverside STEM Lab** ($85K requested): Mobile STEM laboratory for rural middle schools. Status: Approved, currently being disbursed
- **Future Scientists Academy** ($45K requested): Summer STEM program for underrepresented high schoolers. Status: Approved and active
- **Pathway to College** ($125K requested): Comprehensive college access for first-gen students. Status: In review, pending financial clarification
- **Northside Youth Development** ($110K requested): Urban college prep program. Status: Denied due to geographic overlap

#### 2. Community Health Initiative  
**Focus**: Healthcare access in rural and underserved areas  
**Duration**: Jan 2024 - Dec 2025  
**Funding Opportunities**:
- Rural Health Access Grants ($30K-$100K)

**Sample Application**:
- **Rural Health Partners Telehealth** ($75K requested): Expanding telehealth across 5 rural clinics. Status: Recently submitted, in initial review

#### 3. Environmental Conservation Fund
**Focus**: Habitat restoration and climate change mitigation  
**Duration**: Jul 2023 - Jun 2026  
**Funding Opportunities**:
- Habitat Restoration Grants ($15K-$75K, rolling applications)

**Sample Application**:
- **Green Valley Wetland Restoration** ($35K requested): 25-acre wetland restoration along Silver Creek. Status: Completed award, all funds disbursed, outcomes being tracked

### Key Features Demonstrated

#### Application Management
- **Multiple application types**: New grant requests across different programs
- **Person Account applicants**: Individual applicants submit on behalf of organizations
- **Budget attachments**: Each application includes a detailed budget breakdown
- **Application categories**: Basic vs. Special applications
- **Internal status tracking**: Separate from public-facing status

#### Review Process
- **Multi-stage reviews**: Applications go through 3-5 review stages depending on program
  - Stage 1: Eligibility Review
  - Stage 2: Programmatic Review
  - Stage 3: Financial Review
  - Stage 4: Site Visit (for some programs)
  - Stage 5: Final Committee Review
- **Review assignments**: Different reviewers for different stages
- **Review recommendations**: Award, Deny, or Ask for Revisions
- **Review comments**: Detailed feedback at each stage
- **Display order**: Sequential review workflow

#### Decision Making
- **Application decisions**: Final award or denial decisions with rationale
- **Decision timing**: Aligned with published decision release dates
- **Appeal process**: One denied application shows committee review

#### Awards and Disbursements
- **Funding awards**: Linking applications to actual grant awards
- **Award periods**: Start and end dates for grant performance
- **Disbursement schedules**: Multiple payments over time
  - Upfront payments upon award
  - Progress payments tied to reporting
  - Final payments upon completion
- **Payment methods**: Check, EFT, Wire transfers
- **Budget allocations**: Tracking how awarded funds map to budget categories

#### Reporting Requirements
- **Narrative reports**: Progress reports and final reports
- **Financial reports**: Budget vs. actual spending
- **Combined reports**: Integrated narrative and financial reporting
- **Due dates**: Staggered throughout award period
- **Approval workflow**: Requirements go through review and approval

#### Outcome Tracking
- **Outcome definitions**: What success looks like for each program
- **Outcome activities**: Linking outcomes to specific programs, opportunities, and awards
- **Indicator definitions**: Measurable metrics with units of measure
- **Indicator assignments**: Connecting indicators to outcomes and programs
- **Performance periods**: Time-bound measurement windows
- **Target vs. actual**: Setting goals and tracking progress
- **Baseline values**: Starting point for improvement measurement

### Grantee Organizations

The dataset includes six grantee organizations representing different nonprofit types:

1. **Riverside Education Foundation** (Education nonprofit)
   - Contact: Maria Chen, Executive Director
   - Application: Mobile STEM Lab ($85K - Approved)

2. **Future Scientists Academy** (Youth development)
   - Contact: James Mitchell, Program Director  
   - Application: Summer STEM Program ($45K - Approved)

3. **Pathway to College Foundation** (College access)
   - Contact: Dr. Linda Torres, CEO
   - Application: College Access Program ($125K - In Review)

4. **Rural Health Partners** (Healthcare nonprofit)
   - Contact: Robert Kim, Director of Programs
   - Application: Telehealth Network ($75K - Recently Submitted)

5. **Green Valley Conservation Society** (Environmental)
   - Contact: Emily Rodriguez, Conservation Director
   - Application: Wetland Restoration ($35K - Completed)

6. **Northside Youth Development** (Urban youth services)
   - Contact: Michael Washington, Executive Director
   - Application: College Prep Initiative ($110K - Denied)

Each organization has a primary contact who serves as the grant application point person and manages awarded grants.

### Individual Applicants (Person Accounts)

The dataset includes six individual applicants who submit applications on behalf of their organizations:

1. **Maria Chen** - Riverside Education Foundation
2. **James Mitchell** - Future Scientists Academy  
3. **Dr. Linda Torres** - Pathway to College Foundation
4. **Robert Kim** - Rural Health Partners
5. **Emily Rodriguez** - Green Valley Conservation Society
6. **Michael Washington** - Northside Youth Development

Each applicant is linked to their organization via the Contact object, showing the relationship between the Person Account (applicant) and Business Account (grantee organization).

_This documentation was generated by AI and edited by one or more humans. If you spot any errors, please post them to the project [[Issues](https://github.com/Sundae-Shop-Consulting/npc-exploration/issues)](https://github.com/Sundae-Shop-Consulting/npc-exploration/issues)!_