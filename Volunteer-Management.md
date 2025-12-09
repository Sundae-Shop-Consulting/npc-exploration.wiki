# Volunteer Management Demo Org Setup

This guide explains how to create demo orgs with Volunteer Management configuration and sample data for exploring Nonprofit Cloud's Volunteer Management functionality.

## Overview

The Volunteer Management dataset demonstrates how nonprofits can track volunteer initiatives, manage volunteer assignments, and coordinate volunteer activities using Nonprofit Cloud's native volunteer management objects. This includes managing volunteer skills (competencies), tracking volunteer availability, creating job positions and shifts, and recording volunteer hours.

## Demo Org Creation

### Baseline Org (No Quick Start Configuration)

To create a basic scratch org with Volunteer Management permissions enabled:

```
cci org scratch dev vols --default --days 30
cci flow run dev_org
cci task run load_dataset --mapping datasets/volunteer_management/volunteer_mapping.yml --sql_path datasets/volunteer_management/volunteer_data.sql
```

This creates an org with:
- Volunteer Management permission sets assigned
- All core NPC features enabled (Fundraising, Program Management, Grantmaking, Case Management)
- Standard Volunteer Management objects available
- Sample volunteer data loaded

**Use this approach when:** You want to explore Volunteer Management in a standard NPC environment without additional customizations.

### Org with Quick Start Configuration

To create an org with the Volunteer Management Quick Start package configuration:

```
cci flow run volunteer_quick_start_org
```

This creates an org with everything from the baseline org plus:
- Custom Lightning pages for key volunteer objects
- Enhanced page layouts with custom fields
- Quick action buttons for common volunteer tasks
- Path assistants for guided data entry
- Custom flows for automation
- Pre-configured list views and compact layouts
- Custom report types and sample reports
- Record-triggered rollup flows for summary data

**Use this approach when:** You want to see a more fully-featured Volunteer Management configuration similar to what Salesforce Solution Engineering provides to customers.

#### Quick Start Components

The Quick Start configuration includes the following Salesforce-authored components (deployed from an open-source Apache 2.0 licensed package):

**Custom App:**
- Volunteer Management Quick Start - A dedicated app for volunteer coordinators

**Lightning Pages:**
- Record pages for Volunteer Initiative, Job Position, Job Position Shift, Position, Location, Competency, Examination
- Person Account volunteer layout
- Pages for Person Competency, Person Examination, Person Location Availability
- Home page with relevant components

**Quick Actions:**
- Assign Volunteer - Quickly create job position assignments
- Create Competency - Add new skills/competencies
- Create Exam or Background Check - Record certifications
- Key Position Fields - Update critical position information
- Mark Absent / Mark Complete - Update assignment status
- Qualify Volunteer - Link competencies to volunteers
- Record Volunteer Hours - Log time worked
- Use for Volunteer Initiative - Associate records

**Automation:**
- Record-triggered rollups for Donor Gift Summary, Job Position Shifts, and Volunteer Initiatives
- Flow to create volunteers from job position assignments
- Guest user signup flow for volunteer registration
- Validation rules for data quality (e.g., requiring actual start time when marking assignments complete)

**Analytics:**
- Custom report types for Volunteer Initiatives, Job Positions, and Assignments
- Pre-built reports for tracking volunteer activity, capacity, and engagement
- Reports designed for dashboard building

**Custom Fields:**
- External IDs on multiple objects for integration support
- Volunteer signup URL fields
- Feedback fields (motivation, would recommend)
- Formula fields for enhanced usability

## Data

### Dataset Purpose

The volunteer dataset demonstrates realistic volunteer management scenarios for a community-based nonprofit in Seattle. It shows how organizations track volunteers across multiple initiatives with different skill requirements, time commitments, and locations.

### Scenarios Included

The dataset includes three distinct volunteer programs:

1. **Weekend Food Pantry** - A weekly food distribution program requiring food handling skills, customer service, and physical strength (heavy lifting)

2. **Greenlake Park Cleanup Days** - Monthly environmental stewardship activities requiring outdoor work capabilities and physical stamina

3. **After-School Youth Tutoring** - Academic support program requiring experience with children and availability during weekday afternoons

### Volunteer Personas

The dataset includes 10 volunteer personas with varied:
- Skill sets (competencies) ranging from food handling to language support to first aid
- Availability patterns (different locations and time preferences)
- Assignment histories (past, current, and future shifts)
- Engagement levels (some highly active, others occasional)

### Included Objects

The dataset loads data into the following Nonprofit Cloud objects:

#### Core Setup Objects
- **Account** (Person Accounts) - 10 volunteer profiles plus 2 organization accounts
- **Account Record Types** - Business Account and Person Account mappings
- **Competency** - 10 skill types (food handling, customer service, heavy lifting, event setup, outdoor work, children's activities, data entry, driving, Spanish language, first aid/CPR)
- **Operating Hours** - 3 schedules for different program times
- **TimeSlot** - 15 time slots defining when programs operate

#### Volunteer Structure Objects
- **Position** - 6 role types (Food Pantry Volunteer, Lead Volunteer, Park Cleanup Volunteer, Crew Lead, Youth Tutor, Program Assistant)
- **VolunteerInitiative** - 3 main programs with realistic metrics (attendance rates, volunteer counts, total hours)
- **Location** - 3 program sites (community center, park, school)

#### Matching & Qualification Objects
- **Position Qualification** - Links positions to required competencies (14 relationships showing which skills are needed for which roles)
- **PersonLocationAvailability** - 9 volunteer-location-time availability records

#### Assignment & Scheduling Objects
- **JobPosition** - 6 specific volunteer postings with managers, locations, and parent initiatives
- **JobPositionShift** - 9 scheduled shift instances (Saturday mornings, Sunday afternoons, Tuesday evenings)
- **JobPositionAssignment** - 21 volunteer assignments showing scheduled and actual hours, including:
  - Completed assignments (with actual start/end times)
  - Scheduled future assignments
  - Assignments marked as absent
  - Mix of statuses: Scheduled, In Progress, Completed, Cancelled, Absent

### Data Relationships

The dataset demonstrates proper object relationships:
- Person Accounts with assigned record types
- Positions linked to required competencies through Position Qualifications
- Volunteers linked to locations and operating hours through Person Location Availability
- Job Positions created from Positions within Volunteer Initiatives
- Job Position Shifts scheduled for Job Positions
- Job Position Assignments linking volunteers to shifts with status tracking

### Temporal Coverage

The dataset includes:
- **Historical data:** Completed assignments from January 2025
- **Current data:** In-progress assignments for the current month
- **Future data:** Scheduled assignments for upcoming months

This allows exploration of reporting across time periods and status transitions.

## Usage Tips

### Exploring the Data

1. **Start with Volunteer Initiatives:** Navigate to the Volunteer Initiatives object to see the three main programs. Each shows rollup metrics like total hours, volunteer counts, and assignment statistics.

2. **Review Job Positions:** Each initiative has 2 job positions showing specific volunteer roles. These link to generic Positions and show required competencies.

3. **Check Volunteer Profiles:** Person Accounts include:
   - Contact information
   - Associated competencies (skills)
   - Location availability preferences
   - Assignment history through Job Position Assignments

4. **Track Assignments:** Job Position Assignments show:
   - Scheduled vs. actual times
   - Duration tracking
   - Status progressions (Scheduled → In Progress → Completed)
   - Absence tracking

### Common Workflows to Explore

**Volunteer Onboarding:**
1. Create new Person Account with volunteer record type
2. Add competencies through Person Competency records
3. Set location availability through Person Location Availability
4. Review open Job Positions matching volunteer skills

**Shift Management:**
1. Navigate to Job Position
2. View related Job Position Shifts
3. Create Job Position Assignments linking volunteers to shifts
4. Update assignment status as shifts progress (Scheduled → In Progress → Completed)
5. Record actual hours worked

**Volunteer Coordination:**
1. Use list views to see upcoming shifts (included in Quick Start)
2. Identify unfilled positions
3. Match volunteers to opportunities based on competencies
4. Send communications (manual process, not included in dataset)

**Reporting & Analytics:**
- Total volunteer hours by initiative (rollup field on Volunteer Initiative)
- Volunteer engagement metrics (assignment counts, attendance rates)
- Skills inventory (competencies across volunteer base)
- Capacity planning (shifts available vs. filled)

### Understanding Quick Start Enhancements

If using the Quick Start configuration, explore these additional features:

**Path Assistants:**
- Guide users through key stages of Job Position, Job Position Assignment, Position, Volunteer Initiative workflows
- Indicate required vs. optional fields at each stage

**Quick Actions:**
- Try "Assign Volunteer" from a Job Position to create assignments quickly
- Use "Record Volunteer Hours" from Person Account to log time
- Test "Mark Complete" and "Mark Absent" actions on assignments

**Rollup Flows:**
- Create a new Job Position Assignment and watch Volunteer Initiative totals update automatically
- Add hours to an assignment and see parent records recalculate

**Custom Reports:**
- Review pre-built reports in the "Volunteer Management Report" folder
- Note custom report types that join Volunteer Initiatives → Job Positions → Job Position Shifts → Job Position Assignments

## Technical Notes

### Person Account Considerations

The dataset uses Person Accounts for volunteers. Some important technical details:
- Person Accounts have auto-created Contact records (PersonContactId field is read-only)
- The dataset uses CumulusCI's `action: find` functionality to extract Contact IDs for relationship mapping
- Person Account record type (012RL000009LeYMYA0) must exist in your org

### Permission Requirements

Users need these permission sets for full functionality:
- **Volunteer_Management_User** - Basic volunteer management access
- **GroupMembershipPsl** - Required for Person Location Availability and related features
- **VMQS_Custom_Fields** (Quick Start only) - Access to custom fields in Quick Start package

### Scratch Org Features Required

The scratch org definition includes:
- Person Accounts enabled
- Enhanced Person Account features
- Group Membership functionality
- Operating Hours support

### Data Loading Process

The load uses:
- Mapping file: `datasets/volunteer_mapping.yml`
- SQL data: `datasets/volunteer_management/volunteer_storydata.sql`
- CumulusCI bulk data load task for efficient loading
- Proper sequencing to handle lookup dependencies

## Limitations & Known Issues

1. **No Experience Cloud setup:** The dataset does not include Experience Cloud site configuration for volunteer self-service portals (mentioned in NOTICE file but not yet implemented)

2. **Manual verification steps:** Some Quick Start features require manual setup after deployment:
   - Site URLs custom metadata may need updating for volunteer registration flows
   - Some rollup flows may need activation

3. **No historical shift data:** Job Position Shift records don't include historical instances - only current/future shifts are defined

4. **Quick Start metadata overwrites:** The Quick Start deployment modifies standard page layouts and may conflict with existing customizations. Don't deploy to production or orgs with custom volunteer management configuration.

## Source Attribution

The Quick Start configuration components are © Salesforce, Inc. and distributed under the Apache License 2.0. See the [NOTICE file](https://github.com/Sundae-Shop-Consulting/npc-exploration/blob/main/NOTICE) for complete attribution.

The sample dataset, configuration, and anything else in this repository not mentioned elsewhere are © 2025 Sundae Shop Consulting and distributed under the [project license](https://github.com/Sundae-Shop-Consulting/npc-exploration/blob/main/LICENSE).

_This documentation was generated by AI and edited by one or more humans. If you spot any errors, please post them to the project [Issues](https://github.com/Sundae-Shop-Consulting/npc-exploration/issues)!_
