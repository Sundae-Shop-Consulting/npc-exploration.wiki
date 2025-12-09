# Case Management Demo Org Setup

This guide explains how to create demo orgs with Case Management configuration and sample data for exploring Nonprofit Cloud's integrated case management, program enrollment, and outcome tracking capabilities.

## Overview

Case Management in Nonprofit Cloud provides a comprehensive framework for organizations to coordinate services, track client interactions, manage program enrollments, monitor outcomes, and handle complaints. The data model connects case management activities with program delivery and outcome measurement, enabling holistic service delivery tracking.

## Demo Org Creation

### Baseline Org (No Sample Data)

To create a scratch org with Case Management permissions enabled:

```
cci org scratch dev caseman --default --days 30
cci flow run dev_org
```

This creates an org with:
- Case Management permission sets assigned (Investigative Case Management Officer, Social Program Management Caseworker, Benefit Management Caseworker)
- Outcome Management permissions
- Care Plans permission set license
- Advanced Program Management features
- Document Checklist capabilities
- All core NPC features enabled (Fundraising, Program Management, Volunteer Management, Grantmaking)

### Org with Sample Data

Unfortunately, the full case management model requires a couple of org permissions that aren't (yet?) available in scratch org definition files, which is what this automation is using to make all these NPC features available. You have two options:

1. Create a partial dataset that doesn't include anything related to Program Cohorts or Benefit Disbursements
2. Manually enable these two features in Setup before loading the dataset
  a. Setup > Program and Benefit Management Settings > Create and manage program cohorts.
  b. Setup > Benefit Disbursement Settings > Create and manage benefit disbursements.

To create an org with Case Management sample data loaded:

```
cci task run load_dataset --mapping datasets/case_management/casemgmt_mapping.yml --sql_path datasets/case_management/casemgmt_data.sql --drop_missing_schema True
```

Because we've included `drop_missing_schema` in the command, it will run with or without the additional features enabled. The rest of this document assumes you're working with the full dataset.

## Dataset Overview

The Case Management dataset demonstrates scenarios for a human services organization managing family stability, food security, and rental assistance programs. It shows the complete service delivery lifecycle from intake and referral through program enrollment, benefit delivery, care planning, outcome tracking, and complaint resolution.

**Total Records:** 400+ records across 40+ object types

### Dataset Purpose

This dataset demonstrates how Case Management integrates with Program Management, Outcome Management, and Care Planning to deliver coordinated human services. Key workflows include:
- Multiple intake and referral pathways (self-referral, partner organization referral, internal referral)
- Program enrollments with cohort-based group delivery
- Scheduled recurring benefits and one-time benefit distribution
- Care plan development with goals, barriers, and detailed activities
- Outcome measurement with indicator definitions and assignments
- Complaint intake, investigation, and resolution

### Client Profiles

The dataset includes 70 Person Accounts representing service recipients with varied:
- Service needs (housing stability, food security, rental assistance)
- Program enrollment patterns (single program vs. multiple concurrent enrollments)
- Benefit receipt histories (recurring monthly benefits, one-time assistance)
- Case complexity levels (simple intake vs. complex care coordination)

Example clients include:
- **Suzanne Bautista** - Enrolled in Family Stability Services, receiving monthly grocery vouchers and transit passes, with active care plan addressing housing and food insecurity barriers
- **Sarah Ellis** - Youth housing program participant, referred by partner organization, with care plan focused on housing enrollment goals
- **Carolyn Dalton** - Rental Assistance recipient with one-time benefit disbursement to prevent eviction
- **Karl Franklin** - Food Security program participant receiving recurring monthly grocery support

### Program Structure

The dataset includes 3 core service programs:

1. **Family Stability Services** - Comprehensive family support with multiple interventions
   - Spring 2025 cohort with 3 active participants
   - Integrated benefits: transit passes, case management touchpoints
   - Goals: housing stability, food security, barrier resolution

2. **Food Security Supports** - Food assistance program
   - Spring 2025 cohort  
   - Recurring monthly grocery voucher distribution
   - Scheduled benefit sessions with documented completion

3. **Rental Assistance** - Emergency and preventive rental support
   - One-time financial assistance to prevent eviction
   - Rapid response model with quick benefit disbursement
   - Care planning focused on resolving rental arrears

### Referral Pathways

The dataset demonstrates four referral types:

- **Self-Referral (INBOUND):** Clients directly contacting organization for services (Suzanne, Collin)
- **Partner Referral (INBOUND):** External organizations referring clients (Sarah referred by Lynn PLC)
- **Internal Referral (INTERNAL):** Cross-program referrals within organization (Shawn)
- **Outbound Referral:** Organization referring clients to external providers (documented in care plans)

### Included Objects and Record Counts

#### Participant & Account Setup (79 records)
- **Account** - 70 Person Accounts (clients) + 9 Business Accounts (partner organizations)
- **Account Record Types** - Person Account and Business Account mappings
- **Contact** - 16 contacts (standalone client contacts + staff at partner organizations)
- **BusinessHours** - 1 default business hours record for case SLA tracking

#### Case Management Core (23 records)
- **Case** - 5 cases across different service types and complexity levels
- **CaseParticipant** - 5 participant-case relationships with roles
- **InteractionSummary** - 6 documented touchpoints (intake appointments, phone calls, orientations)
- **Referral** - 4 referrals demonstrating self, partner, and internal referral flows
- **CaseProgram** - 5 links connecting cases to their primary programs

#### Program Management (18 records)
- **Program** - 3 distinct service programs
- **ProgramCohort** - 2 cohorts for group-based program delivery (Spring 2025 cohorts)
- **ProgramEnrollment** - 5 active enrollments
- **ProgramCohortMember** - 4 cohort memberships
- **RecurrenceSchedule** - 3 schedules (monthly, quarterly, biweekly patterns)

#### Benefit Delivery (34 records)
- **UnitOfMeasure** - 2 units (Count, Percent)
- **BenefitType** - 3 types (Grocery Vouchers, Rental Assistance Payment, Transit Passes)
- **Benefit** - 3 benefit definitions tied to programs
- **BenefitSchedule** - 3 schedules defining benefit delivery patterns
- **BenefitSession** - 6 sessions (mix of Completed and Scheduled statuses)
- **BenefitAssignment** - 3 assignments linking clients to benefits
- **BenefitScheduleAssignment** - 3 links between schedules and assignments
- **BenefitDisbursement** - 4 actual benefit distributions with completion dates

#### Care Plan Management (32 records)
- **CarePlanTemplate** - 2 templates (Family Stability - Standard, Youth Housing - Intensive)
- **CarePlan** - 4 active care plans
- **CarePlanDetail** - 5 care plan elements (assessments, actions, services)
- **GoalDefinition** - 5 goal templates (housing stability, resolve arrears, food security, housing program enrollment, legal aid connection)
- **GoalAssignment** - 5 individual goals assigned to clients with start/end dates
- **GoalAssignmentDetail** - 5 goal milestone details
- **CarePlanTemplateGoal** - 4 goal templates embedded in care plan templates
- **CarePlanTemplateBenefit** - Template-benefit associations (structure exists)
- **CareBarrier** - 4 identified barriers (eviction notice, food insecurity, job loss, unstable employment)
- **CareBarrierType** - 3 barrier types (Housing, Income/Financial, Food)
- **CodeSet** - 4 standardized codes (housing, income, food, legal issues)
- **CodeSetBundle** - 1 bundle grouping related codes

#### Outcome Management (15 records)
- **Outcome** - 4 outcomes (food insecurity reduction, housing stability improvement, employment increase, mental health access) with varied statuses
- **IndicatorDefinition** - 2 measurable indicators (households retaining housing, clients with improved food security)
- **IndicatorAssignment** - 3 indicator tracking assignments linking outcomes to programs
- **OutcomeActivity** - 3 activities toward outcomes (pantry distributions, housing check-ins, job workshops)

#### Complaint Management (6 records)
- **PublicComplaint** - 3 complaint records with varied confidentiality and reporting requirements
- **ComplaintCase** - 2 links between complaints and underlying cases
- **ComplaintParticipant** - 3 participant records (complainants, representatives)

### Data Relationships

The dataset demonstrates proper object relationships across the entire service delivery ecosystem:

**Case-Centric Flow:**
- Person Account → Case (client as case subject)
- Case → CaseParticipant (multiple individuals involved with roles)
- Case → InteractionSummary (documented touchpoints over time)
- Case → CaseProgram → Program (services being delivered)
- Case → Referral (how client entered or exited services)
- Case → CarePlan (coordinated service plan)
- Case → CareBarrier (obstacles identified)
- Case → ComplaintCase → PublicComplaint (issues raised)

**Program-Centric Flow:**
- Program → ProgramEnrollment → Person Account (who's enrolled)
- Program → ProgramCohort → ProgramCohortMember → ProgramEnrollment (group delivery)
- Program → Benefit → BenefitSchedule → BenefitSession (what's delivered and when)
- Program → CaseProgram → Case (cases served by program)
- Program → Outcome → IndicatorDefinition (what's being measured)
- Program → OutcomeActivity (actions toward outcomes)

**Benefit Delivery Chain:**
- Benefit → BenefitSchedule (defines delivery pattern)
- BenefitSchedule → RecurrenceSchedule (monthly/quarterly/etc timing)
- BenefitSchedule → BenefitSession (individual delivery instances)
- BenefitSchedule → BenefitScheduleAssignment → BenefitAssignment (who receives)
- BenefitAssignment → ProgramEnrollment (tied to enrollment)
- BenefitSession → BenefitDisbursement (actual delivery with completion dates)

**Care Planning Hierarchy:**
- CarePlanTemplate → CarePlanTemplateGoal → GoalDefinition (goals in template)
- CarePlan → GoalAssignment → GoalDefinition (actual goals assigned)
- GoalAssignment → GoalAssignmentDetail (milestones and progress)
- CarePlan → CarePlanDetail (specific interventions)
- CarePlan → CareBarrier → CareBarrierType → CodeSet (obstacles and coding)

### Temporal Coverage

The dataset spans January 2025 - January 2026 and includes:
- **Historical data:** Completed benefit sessions (Sept-Nov 2025), closed interactions, resolved barriers
- **Current data:** Active cases, in-progress enrollments, current cohort participation
- **Future data:** Scheduled benefit sessions (Jan 2026), planned outcomes, upcoming care plan activities
- **Status progression examples:** BenefitSessions moving from Scheduled → Completed; Outcomes from Planned → In Progress → Completed

This temporal range allows exploration of:
- Service delivery over time
- Benefit disbursement patterns (monthly recurring vs one-time)
- Goal progress tracking
- Outcome measurement across program cycles
- Complaint resolution timelines

_This documentation was generated by AI and edited by one or more humans. If you spot any errors, please post them to the project [Issues](https://github.com/Sundae-Shop-Consulting/npc-exploration/issues)!_