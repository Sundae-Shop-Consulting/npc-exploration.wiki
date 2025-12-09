Below is a **complete draft wiki page** for your **Group Membership dataset**, modeled on the structure, tone, and level of detail of the Case Management wiki you shared. It incorporates all objects and relationships found in your SQL file  and frames the dataset around Nonprofit Cloud’s **Group Membership**, **Households**, and **Party Relationship** features.

---

# Group Membership Demo Org Setup

This guide explains how to create demo orgs with Group Membership configuration and sample data for exploring the Nonprofit Cloud household model, party relationships, and group-based account/contact structures.

## Overview

Group Membership in the new Salesforce Nonprofit Cloud provides a flexible framework for modeling households, family structures, organization–client relationships, and other social or relational groupings. It uses a set of platform-standard objects—including **PartyRelationshipGroup**, **AccountContactRelation**, **PartyRoleRelation**, and the **Account/Contact relationship model**—to represent:

* Multi-person households
* Overlapping households
* Financial advisory and organizational relationships
* Contact-to-contact relationships (parent/child, spouses, siblings)

These capabilities support downstream NPC scenarios such as fundraising, service delivery, case management, volunteer management, and household-level reporting.

## Demo Org Creation

### Baseline Org (No Sample Data)

To create a scratch org with the Group Membership model enabled:

```bash
cci org scratch dev groupmembers --default --days 30
cci flow run dev_org
```

This will create an org with:

* Person Accounts enabled
* Household account record types available
* Contact-to-contact relationships
* Account-to-account relationships
* All core NPC data model objects required for party and group relationships

### Org with Sample Data Loaded

To load the Group Membership dataset:

```bash
cci task run load_dataset --mapping datasets/group_membership/group_membership_mapping.yml --sql_path datasets/group_membership/group_membership_data.sql
```
## Dataset Overview

This dataset demonstrates **three family systems**, **one blended/overlapping household**, and **two external organizations** connected through advisory relationships. It is built to illustrate real-world scenarios such as:

* Parents, spouses, step-parents, and children in multiple households
* Multi-household membership (e.g., children who are part of two households)
* Sibling sets
* Dual-parent family units with varying primary members
* A financial institution holding advising relationships with client households
* Foundation/agency organizational accounts

Objects included:

* **Account**, **Contact**
* **AccountContactRelation** (household membership)
* **PartyRelationshipGroup** (household groups)
* **AccountAccountRelation** (financial advisory)
* **ContactContactRelation** (spouse/parent/child/sibling)
* **PartyRoleRelation** (relationship definitions)

## Dataset Purpose

This dataset is designed to demonstrate how NPC supports:

* Household membership and overlapping households
* Assigning a primary household and a primary household member
* Modeling family structures
* Representing relationships among contacts and accounts
* Linking household accounts to external organizations
* Building realistic rollups, segmentation models, and grant/benefit eligibility logic

Use cases supported:

* Household-level fundraising (shared giving rollups)
* Service delivery to family units
* Running demographic and household analytics
* Modeling parent/child custody or blended family arrangements
* Linking financial firms or partner organizations to client households

## Household Personas

The dataset contains **four household groups**:

### 1. **Price Household**

Members:

* James Price (primary)
* Grace Price
* Alex Price-Greenberg (child)

Highlights:

* Married couple with one child
* Child also belongs to a second household (blended family)

### 2. **Price-Greenberg Household**

Members:

* Alex Price-Greenberg
* Sam Mason (primary member for this group)

Highlights:

* Represents a blended/overlapping household
* Demonstrates how a child can have two active households
* Shows multi-household membership for adults and children

### 3. **Torres Household**

Members:

* Soledad Torres (primary)
* Javier Torres
* Three children: Diego, Mat, Izzy

Highlights:

* Large household with both parents and multiple children
* Extensive parent/child relationships
* Sibling relationships fully modeled

### 4. **Mason Household**

Members:

* Sam Mason (primary)
* Leah Mason

Highlights:

* Simple two-adult household
* Sam also participates in the overlapping Price-Greenberg household

## Organizations and Advisory Relationships

Two organizations are included:

1. **Cumulus Cloud Bank**
2. **Mountain Rise Foundation**

**Cumulus Cloud Bank** is linked via **financial advisory relationships** to:

* Mason Household
* Torres Household

These are modeled using **AccountAccountRelation** and the corresponding **PartyRoleRelation** definitions for:

* Financial Advisory Firm
* Financial Advisory Client

## Included Objects and Record Counts

### Account & Contact Setup (26 records)

* **Account** – 16 records

  * 10 Person Accounts (individuals)
  * 4 Household Accounts
  * 2 Organizational Accounts
* **Account_rt_mapping** – 3 record type mappings
* **Contact** – 10 contacts linked to their Person Accounts

### Grouping & Household Structures (14 records)

* **PartyRelationshipGroup** – 4 groups (one per household)
* **AccountContactRelation** – 12 relationships mapping contacts to one or more groups

  * Includes primary vs non-primary households
  * Shows children in multiple groups
  * Includes primary member flags

### Relationship Definitions (6 records)

* **PartyRoleRelation** – 6 relationship role definitions including:

  * Parent ↔ Child
  * Spouse ↔ Spouse
  * Sibling ↔ Sibling
  * Financial Advisory Client ↔ Firm

### Inter-Account Relationships (4 records)

* **AccountAccountRelation** – 4 records showing:

  * Cumulus Cloud Bank advising two households
  * Bidirectional AAR relationships

### Contact-to-Contact Relationships (28 records)

Includes:

* Spouse pairs (Price, Torres, Mason households)
* Parent/Child relationships for all three families
* Sibling relationships among all Torres children
* Bidirectional inverses for all above

## Data Relationships

The dataset demonstrates accurate relationship modeling for NPC’s Party Relationship framework.

### Household-Centric Relationships

* Household Account → PartyRelationshipGroup → AccountContactRelation → Contact
* Each group has one **primary member**
* Contacts may belong to **multiple households** (e.g., Alex)
* Household Accounts are **Business Accounts**, not Person Accounts

### Family Relationships (Contact-to-Contact)

Modeled using:

* **PartyRoleRelation** (role definitions)
* **ContactContactRelation** (actual connections)

Includes:

* Spouse ↔ Spouse
* Parent ↔ Child (with correct inverse records)
* Sibling ↔ Sibling

### Organization ↔ Household Relationships

Modeled using:

* **AccountAccountRelation**
* **Financial Advisory Client/Firm** role pairing

Used to demonstrate:

* Partnerships
* Service provider relationships
* Fundraising or grantmaking reporting rollups

## Example Scenarios

The dataset supports exploration of dynamic, realistic situations.

### Blended Family Example

* Alex Price-Greenberg appears in **two households**:

  * Price Household (with parents James & Grace)
  * Price-Greenberg Household (with Sam Mason)

This is useful for:

* Case management
* Benefit eligibility
* Donor householding
* Analytics involving shared custody or blended families

### Multi-Child Household Example

The Torres household models:

* Two-parent household
* Three children
* Full sibling relationships
* Multiple parent-child relationships

### External Advisory Relationships

Cumulus Cloud Bank serves as:

* Financial Advisory Firm → Mason Household
* Financial Advisory Firm → Torres Household

This enables:

* Relationship management scenarios
* Corporate partnership modeling
* Cross-account hierarchy and segmentation

## Temporal Coverage

The dataset is **not time-based** (no date fields), making it ideal for scratch orgs and reusable demonstrations. It focuses on **structural relationships**, not historical progression.

_This documentation was generated by AI and edited by one or more humans. If you spot any errors, please post them to the project [Issues](https://github.com/Sundae-Shop-Consulting/npc-exploration/issues)!_