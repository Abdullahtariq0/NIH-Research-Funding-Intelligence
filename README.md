# NIH Research Funding Intelligence
### by The Data Developers · Available on Snowflake Marketplace

[![Snowflake Marketplace](https://img.shields.io/badge/Snowflake-Marketplace-29B5E8?style=flat&logo=snowflake&logoColor=white)](https://app.snowflake.com/marketplace)
[![License](https://img.shields.io/badge/License-Commercial-blue.svg)](https://thedatadevelopers.com)
[![Updated](https://img.shields.io/badge/Updated-Monthly-brightgreen.svg)]()

---

## Overview

The NIH funds over **$40 billion** in biomedical research annually — making it the single largest source of disease-area investment signals in the world.

This Snowflake Marketplace listing brings that intelligence directly into your Snowflake environment, structured, cleaned, and query-ready from day one.

NIH funding precedes clinical trials by **3–7 years** — making this database the earliest quantifiable signal available for identifying where the next wave of biomedical research and drug development is heading.

---

## What's Included

| Table | Description | Key Columns |
|---|---|---|
| `projects` | Core grant awards — the central fact table | `appl_id`, `project_title`, `abstract_text`, `award_amount`, `project_start_date`, `project_end_date` |
| `organizations` | Institutions receiving the grant | `org_name`, `org_city`, `org_state`, `org_country`, `org_type` |
| `principal_investigators` | All PIs associated with each grant | `full_name`, `profile_id`, `is_contact_pi`, `title` |
| `funding_ics` | NIH Institutes & Centers funding each grant | `name`, `abbreviation`, `code`, `total_cost` |
| `spending_categories` | RCDC disease & research categories | `category_name` |
| `project_terms` | Keywords associated with each grant | `terms`, `source` |
| `pmids` | Published research outputs from each grant | `pmid` |
| `study_sections` | Scientific review groups that evaluated grants | `srg_code`, `name` |
| `project_num_splits` | Grant number components | `activity_code`, `ic_code`, `serial_num` |
| `program_officers` | NIH program officers managing grants | `full_name`, `first_name`, `last_name` |
| `covid_responses` | COVID-19 response codes | `covid_response_code` |

**Scale:** 500,000+ grant records · Decades of NIH funding history · Updated monthly

---

## Schema Diagram
