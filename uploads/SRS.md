# Society for Rare
## Website & Platform Specification

Version: 2.0

---

# 1. Vision

Society for Rare is not a conventional organizational website.

It is a global, AI-powered rare disease knowledge platform designed to accelerate research, improve awareness, connect stakeholders, and make rare disease information freely accessible.

The platform should feel closer to a biomedical knowledge ecosystem than a traditional website.

Every page should answer one or more of these questions:

• What is this disease?
• Who is researching it?
• Which genes are involved?
• What treatments exist?
• Which organizations are working on it?
• Where are ongoing clinical trials?
• What knowledge resources are available?

The platform should be useful for:

- Researchers
- Clinicians
- Medical students
- Patients
- Caregivers
- Advocacy organizations
- Biotechnology companies
- Pharmaceutical companies
- Policy makers

The website is intended to become one of the world's largest open knowledge platforms dedicated to rare diseases.

Rather than publishing isolated articles, every piece of information should become part of an interconnected biomedical knowledge graph.

The website should be designed for long-term scalability. It must comfortably support:

- 10,000+ diseases
- 30,000+ organizations
- 100,000+ publications
- Millions of variants
- Millions of relationships between biomedical entities

The platform should be modular, database-driven, and AI-ready from the beginning.

No important biomedical information should be duplicated. Every entity should have a single source of truth, with relationships connecting all modules together.

# 2. Design Philosophy

The Society for Rare platform is built upon a set of architectural principles that must remain consistent throughout the project.

These principles should guide every page, every database table, every workflow, and every future feature.

---

## 2.1 Disease-Centric Architecture

The disease is the central object of the platform.

Every other entity exists in relation to one or more diseases.

Examples include:

- Genes
- Variants
- Proteins
- Phenotypes
- Treatments
- Drugs
- Clinical Trials
- Organizations
- Researchers
- Publications
- Knowledge Articles

Users should always be able to navigate naturally from one related entity to another.

Example:

Disease
→ Genes
→ Variants
→ Protein
→ Drug
→ Clinical Trial
→ Research Organization

The disease should never be treated as a simple article.

Instead, it is a dynamic hub generated from structured database relationships.

---

## 2.2 Atlas-First Navigation

Unlike conventional biomedical websites that organize information as lists or directories, Society for Rare is built around an interactive atlas.

The Atlas is one of the primary navigation experiences.

Users should be able to explore:

- Diseases
- Organizations
- Research laboratories
- Hospitals
- Universities
- Research centers
- Clinical trials
- Geographic distribution

through interactive maps, filters, and connected knowledge.

Maps should become discovery tools rather than decorative components.

---

## 2.3 Database-Driven Platform

Every page should be generated from structured data.

No important biomedical information should be manually duplicated across multiple pages.

Instead:

Database

↓

Relationships

↓

Dynamic Pages

↓

Search

↓

AI

This ensures consistency, scalability, and maintainability.

---

## 2.4 Single Source of Truth

Every entity exists exactly once within the database.

Examples:

A gene should have one record.

A disease should have one record.

A treatment should have one record.

An organization should have one record.

Every page references these records rather than copying information.

This minimizes inconsistencies and enables future AI reasoning.

---

## 2.5 AI-Ready Architecture

The platform should be designed so AI systems can understand relationships between entities.

Rather than storing information as isolated text, knowledge should be represented as structured objects connected by relationships.

Examples:

Disease
↔ Gene

Gene
↔ Variant

Variant
↔ Protein

Disease
↔ Treatment

Treatment
↔ Drug

Disease
↔ Clinical Trial

Organization
↔ Researcher

Publication
↔ Disease

This enables semantic search, recommendation systems, retrieval-augmented generation (RAG), and future AI assistants.

---

## 2.6 Research Before Presentation

The platform prioritizes scientific accuracy over visual appearance.

Every page should be built from verified, structured, referenced information.

Design exists to improve accessibility—not to distract from the science.

Content quality always takes priority over visual complexity.

---

## 2.7 Evidence-Based Knowledge

Every biomedical statement should be traceable to a reliable source whenever possible.

Preferred evidence sources include:

- Peer-reviewed publications
- Clinical guidelines
- Clinical trial registries
- Orphanet
- OMIM
- ClinVar
- UniProt
- GeneReviews
- PubMed
- NCBI resources

Whenever possible, evidence should be linked directly to the relevant database object.

---

## 2.8 Modular Design

Every module should function independently while remaining connected to the larger platform.

Examples include:

Disease Database

Organization Database

Knowledge Hub

Atlas

Researcher Portal

Admin Portal

Calendar

Search

Future modules should be addable without requiring major architectural changes.

---

## 2.9 Progressive Growth

The platform should be designed for long-term expansion.

Version 1 may contain hundreds of diseases.

Future versions should comfortably support:

- 10,000+ diseases
- Hundreds of thousands of publications
- Tens of thousands of organizations
- Millions of variants
- Millions of biomedical relationships

The architecture should never assume a fixed amount of data.

---

## 2.10 Clean Institutional Design

The visual identity should communicate scientific credibility.

The interface should feel:

- Modern
- Minimal
- Professional
- Calm
- Accessible
- Research-focused

Avoid excessive animations, decorative graphics, or unnecessary visual noise.

Content should remain the primary focus.

---

## 2.11 Accessibility

The platform should be usable by the widest possible audience.

This includes:

- Mobile devices
- Tablets
- Desktop computers
- Screen readers
- Keyboard navigation
- High-contrast viewing
- Fast-loading connections

Accessibility should be considered a core requirement rather than an optional enhancement.

---

## 2.12 Future-Proof Foundation

The website should not be viewed as a finished product.

Instead, it is the foundation of a long-term biomedical knowledge ecosystem.

Future capabilities may include:

- AI assistants
- Personalized dashboards
- Knowledge graph visualization
- Research collaboration tools
- Rare disease analytics
- Drug discovery pipelines
- Clinical decision support
- API access
- Public datasets

The architecture should be flexible enough to support these future developments without requiring a complete redesign.

# 3. Information Architecture

The Society for Rare platform consists of multiple interconnected modules.

Each module serves a specific purpose while sharing the same underlying biomedical database.

The platform should feel like one unified ecosystem rather than separate websites.

---

# Platform Architecture

Society for Rare

│

├── Home

├── Disease Atlas

├── Disease Database

├── Organization Database

├── Knowledge Hub

├── Calendar

├── About Us

├── Contact

├── Search

│

├── Researcher Portal (Private)

│      ├── Dashboard
│      ├── My Diseases
│      ├── Drafts
│      ├── Submissions
│      ├── Publications
│      ├── Profile
│      └── Notifications
│

└── Admin Portal (Private)

       ├── Dashboard
       ├── Disease Review
       ├── User Management
       ├── Organizations
       ├── Knowledge Articles
       ├── Calendar
       ├── Media Library
       ├── Analytics
       └── System Settings

---

# 3.1 Home

The homepage should introduce visitors to Society for Rare and provide direct access to the platform's major features.

The homepage should answer three questions immediately:

• What is Society for Rare?

• What can I explore?

• How can I contribute?

Primary homepage sections include:

- Hero
- Mission
- Featured Diseases
- Disease Atlas Preview
- Knowledge Hub Preview
- Latest Research
- Upcoming Events
- Platform Statistics
- Call to Action

The homepage should act as a gateway rather than a content-heavy landing page.

---

# 3.2 Disease Atlas

The Atlas is one of the platform's flagship features.

It provides a geographic view of the global rare disease ecosystem.

The Atlas should allow users to explore:

- Research laboratories
- Universities
- Hospitals
- Patient organizations
- Non-profit organizations
- Biotechnology companies
- Pharmaceutical companies
- Clinical trial centers

Users should be able to filter by:

- Disease
- Country
- Organization Type
- Research Area
- Therapeutic Area

The Atlas should integrate directly with the Organization Database.

---

# 3.3 Disease Database

The Disease Database is the scientific core of the platform.

Every disease has its own structured page.

Disease pages are generated dynamically from the database.

Each disease connects to:

- Genes
- Variants
- Proteins
- Phenotypes
- Biomarkers
- Treatments
- Drugs
- Clinical Trials
- Organizations
- Publications
- Knowledge Articles

The Disease Database serves as the central node connecting all biomedical information.

---

# 3.4 Organization Database

Organizations are independent entities within the platform.

Examples include:

- Universities
- Hospitals
- Research Institutes
- Biotechnology Companies
- Pharmaceutical Companies
- Patient Advocacy Organizations
- Government Agencies

Each organization should have its own dedicated profile page containing:

- Overview
- Research Areas
- Diseases
- Researchers
- Projects
- Publications
- Clinical Trials
- Website
- Contact Information

Organizations should be linked to diseases rather than embedded within disease pages.

---

# 3.5 Knowledge Hub

The Knowledge Hub contains educational and research-oriented content.

Unlike the Disease Database, these are editorial articles rather than structured biomedical objects.

Content categories may include:

- Research Articles
- Disease Guides
- Therapeutic Technologies
- Genomics
- Transcriptomics
- Bioinformatics
- AI in Medicine
- Drug Discovery
- Clinical Research
- Rare Disease Awareness

Knowledge articles may reference diseases, organizations, genes, or treatments.

---

# 3.6 Calendar

The Calendar provides a centralized schedule of relevant events.

Examples include:

- Rare Disease Awareness Days
- Conferences
- Workshops
- Webinars
- Research Deadlines
- Grant Opportunities
- Society for Rare Events

Events may be linked to diseases or organizations when appropriate.

---

# 3.7 About Us

The About section introduces Society for Rare as an organization.

Major sections include:

- Mission
- Vision
- Our Story
- Core Values
- Executive Team
- Research Teams
- Careers / Join Us
- Contact
- Frequently Asked Questions

This section focuses on the people and mission behind the platform rather than biomedical knowledge.

---

# 3.8 Contact

The Contact section provides communication channels for different audiences.

Examples include:

- General inquiries
- Research collaborations
- Partnership requests
- Technical support
- Media inquiries

A secure contact form should also be available.

---

# 3.9 Global Search

Search should be available from every page.

Rather than searching only articles, it should search the entire knowledge graph.

Searchable entities include:

- Diseases
- Genes
- Variants
- Proteins
- Drugs
- Treatments
- Organizations
- Researchers
- Clinical Trials
- Publications
- Knowledge Articles

Search results should clearly indicate the entity type.

Example:

LMNA
Gene

Lamin A/C Muscular Dystrophy
Disease

University of Oxford
Organization

NCT01234567
Clinical Trial

---

# 3.10 Researcher Portal (Private)

The Researcher Portal is available only to approved researchers.

Authentication is performed using Google Sign-In.

After approval, researchers gain access to:

Dashboard

My Assigned Diseases

Draft Management

Submission History

Knowledge Contributions

Personal Profile

Notifications

The Researcher Portal is designed to support collaborative scientific content creation.

---

# 3.11 Admin Portal (Private)

The Admin Portal manages the entire platform.

Administrators can:

Approve diseases

Review submissions

Manage users

Manage organizations

Publish articles

Manage events

Upload media

View analytics

Configure platform settings

Every action should be logged to maintain transparency and accountability.

---

# 3.12 Navigation Philosophy

Navigation should remain simple despite the platform's complexity.

Top-level navigation should contain only the primary public modules.

Suggested navigation:

Home

Atlas

Diseases

Knowledge Hub

Calendar

About

Contact

A universal search bar should be accessible from every page.

Authenticated users should additionally see:

Researcher Portal

or

Admin Portal

depending on their permissions.

# 4. Sitemap & Navigation Structure

The Society for Rare platform should use a clear, intuitive, and scalable navigation system.

The navigation should remain simple for first-time visitors while allowing deep exploration of biomedical knowledge.

The sitemap is divided into:

- Public Pages
- Public Database Modules
- Authenticated Researcher Portal
- Administrator Portal

---

# 4.1 Public Sitemap

```
/

Home

├── Atlas
│
├── Diseases
│     ├── Disease Page
│     ├── Disease Category
│     └── Disease Search
│
├── Organizations
│     ├── Organization Page
│     ├── Organization Search
│     └── Map View
│
├── Knowledge Hub
│     ├── Articles
│     ├── Categories
│     └── Search
│
├── Calendar
│
├── About
│     ├── Mission
│     ├── Vision
│     ├── Our Story
│     ├── Executive Team
│     ├── Research Teams
│     ├── Careers
│     └── FAQ
│
├── Contact
│
└── Search
```

---

# 4.2 Homepage

URL

```
/
```

Purpose

Introduce Society for Rare.

Provide access to every major feature.

Sections

- Hero
- Mission
- Featured Diseases
- Atlas Preview
- Knowledge Hub Preview
- Latest Updates
- Calendar Preview
- Platform Statistics
- Call to Action

---

# 4.3 Disease Atlas

URL

```
/atlas
```

Purpose

Interactive exploration of the rare disease ecosystem.

Features

- Interactive world map

- Filters

- Organization markers

- Disease filters

- Country filters

- Search

Every marker should open the organization profile.

---

# 4.4 Disease Database

Main URL

```
/diseases
```

Purpose

Directory of every disease within the platform.

Users should be able to browse by

- Disease name

- Category

- Body system

- Inheritance

- Prevalence

- Alphabetical order

- Search

---

# Individual Disease Page

Example

```
/diseases/lama2-muscular-dystrophy
```

Every disease receives its own permanent URL.

The page is generated dynamically from the database.

---

# Disease Category

Example

```
/diseases/category/neuromuscular
```

or

```
/diseases/category/metabolic
```

Shows every disease within a category.

---

# 4.5 Organization Database

Main URL

```
/organizations
```

Purpose

Directory of organizations working in rare diseases.

Browse by

- Country

- Organization Type

- Disease

- Research Area

---

Individual Organization

Example

```
/organizations/indian-institute-of-science
```

Contains

- Overview

- Diseases

- Researchers

- Publications

- Clinical Trials

- Projects

---

# Organization Map

```
/organizations/map
```

Alternative geographic view.

---

# 4.6 Knowledge Hub

Main URL

```
/knowledge
```

Purpose

Educational articles and scientific resources.

Categories

```
/knowledge/genetics

/knowledge/bioinformatics

/knowledge/gene-therapy

/knowledge/drug-discovery

/knowledge/diagnostics

/knowledge/ai
```

Every article

```
/knowledge/article/article-slug
```

---

# 4.7 Calendar

```
/calendar
```

Displays

- Conferences

- Awareness Days

- Webinars

- Workshops

- Society Events

Month and agenda views should be available.

---

# 4.8 About

Main URL

```
/about
```

Subpages

```
/about/story

/about/mission

/about/team

/about/team/harsha-anand

/about/research-teams

/about/careers

/about/faq
```

Every executive receives a profile page.

---

# 4.9 Contact

```
/contact
```

Includes

- Contact Form

- Collaboration

- Technical Support

- Media

- General Inquiry

---

# 4.10 Global Search

```
/search
```

Users can search across every database.

Entity types

Disease

Gene

Variant

Protein

Organization

Researcher

Publication

Drug

Treatment

Clinical Trial

Knowledge Article

Search should support autocomplete.

---

# 4.11 Researcher Portal

Private

```
/portal
```

Dashboard

```
/portal/dashboard
```

My Diseases

```
/portal/diseases
```

Drafts

```
/portal/drafts
```

Submissions

```
/portal/submissions
```

Knowledge Articles

```
/portal/articles
```

Profile

```
/portal/profile
```

Notifications

```
/portal/notifications
```

Authentication should be handled through Google Sign-In.

Users cannot self-publish.

All content follows the editorial workflow.

---

# 4.12 Admin Portal

Private

```
/admin
```

Dashboard

```
/admin/dashboard
```

Disease Management

```
/admin/diseases
```

Organization Management

```
/admin/organizations
```

Knowledge Hub

```
/admin/articles
```

Researcher Management

```
/admin/researchers
```

Calendar Management

```
/admin/calendar
```

Media Library

```
/admin/media
```

Analytics

```
/admin/analytics
```

System Settings

```
/admin/settings
```

Only administrators have access.

Every administrative action should be logged.

---

# 4.13 Navigation Bar

The primary navigation should remain intentionally simple.

Desktop Navigation

```
Logo

Home

Atlas

Diseases

Knowledge Hub

Calendar

About

Contact

Search

Login
```

Logged-in researchers see

```
Portal
```

Administrators see

```
Admin
```

---

# 4.14 Footer

The footer should contain:

Quick Links

Resources

Social Media

Contact Information

Copyright

Privacy Policy

Terms of Use

Accessibility Statement

Newsletter Subscription

The footer should appear consistently across every public page.

# 5. Homepage Specification

The homepage is the public gateway to the Society for Rare platform.

Its purpose is not to overwhelm visitors with information, but to clearly communicate the organization's mission, highlight the platform's major capabilities, and guide users toward meaningful exploration.

The homepage should feel modern, trustworthy, research-focused, and accessible.

Unlike traditional organizational websites, the homepage should act as an entry point into a biomedical knowledge ecosystem.

---

# 5.1 Objectives

The homepage should enable visitors to immediately understand:

- What Society for Rare is.
- Why the platform exists.
- What information is available.
- How they can explore the platform.
- How they can contribute.

Within the first few seconds, visitors should recognize that this is a scientific platform dedicated to rare diseases rather than a conventional informational website.

---

# 5.2 Page Structure

The homepage should contain the following sections in order.

```
Navigation

↓

Hero

↓

Mission

↓

Platform Overview

↓

Featured Diseases

↓

Disease Atlas Preview

↓

Knowledge Hub Preview

↓

Latest Updates

↓

Upcoming Events

↓

Platform Statistics

↓

Call to Action

↓

Footer
```

Each section should have a clear purpose.

No section should exist purely for decoration.

---

# 5.3 Navigation Bar

The navigation bar should remain visible while scrolling.

Desktop Navigation

```
Logo

Home

Atlas

Diseases

Knowledge Hub

Calendar

About

Contact

Search

Login
```

Authenticated users should additionally see:

Research Portal

or

Admin Portal

depending on their role.

---

## Navigation Requirements

REQ-HP-001

The navigation bar shall remain sticky during scrolling.

REQ-HP-002

The navigation bar shall collapse into a hamburger menu on mobile devices.

REQ-HP-003

The search icon shall always remain accessible.

REQ-HP-004

The active page shall be visually highlighted.

REQ-HP-005

Navigation transitions shall be smooth and responsive.

---

# 5.4 Hero Section

The Hero is the most important section of the homepage.

It should immediately communicate the mission of Society for Rare.

The hero should occupy approximately 80–100% of the initial viewport height on desktop devices.

---

## Hero Layout

```
------------------------------------------------

                 Headline

             Supporting Text

        Primary CTA    Secondary CTA

             Background Illustration

------------------------------------------------
```

---

## Hero Headline

Example

```
Accelerating Rare Disease
Research Through
Knowledge, Collaboration,
and Innovation.
```

The wording may evolve over time, but the message should remain clear and inspiring.

---

## Hero Description

A short paragraph describing the platform.

Example:

"Society for Rare is a global biomedical platform connecting diseases, researchers, organizations, and scientific knowledge to accelerate rare disease research and awareness."

---

## Hero Buttons

Primary

```
Explore the Atlas
```

Secondary

```
Browse Diseases
```

Optional tertiary action

```
Join Our Research Community
```

---

## Hero Background

The background should remain elegant and scientific.

Recommended elements include:

- Soft gradients
- Abstract molecular structures
- DNA-inspired patterns
- Network connections
- Subtle biomedical illustrations

Avoid stock photography.

Avoid crowded imagery.

---

## Hero Requirements

REQ-HP-010

The hero shall contain one primary headline.

REQ-HP-011

The hero shall contain one supporting paragraph.

REQ-HP-012

The hero shall contain at least two call-to-action buttons.

REQ-HP-013

The hero shall remain readable on all screen sizes.

REQ-HP-014

Background graphics shall never interfere with text readability.

---

# 5.5 Mission Section

Immediately following the hero, visitors should encounter the organization's mission.

Layout

```
Headline

Mission Statement

Three Core Pillars
```

---

## Core Pillars

Three cards.

```
Awareness

Education and public understanding
of rare diseases.

--------------------------------

Research

Supporting scientific discovery
through collaboration.

--------------------------------

Community

Connecting researchers,
clinicians, organizations,
patients, and advocates.
```

Each card should contain:

- Icon
- Title
- Short description

---

# 5.6 Platform Overview

This section introduces the platform's primary modules.

Layout

```
Atlas

Diseases

Organizations

Knowledge Hub
```

Each module appears as an interactive card.

Each card contains:

- Illustration

- Short description

- Learn More button

Selecting a card navigates to the corresponding module.

---

# 5.7 Featured Diseases

The homepage should highlight several diseases.

Purpose

Introduce visitors to the Disease Database.

Display

```
Disease Card

Image

Disease Name

Category

Inheritance

Short Summary

View Disease
```

Cards should be generated dynamically from the database.

Featured diseases may rotate automatically.

---

# 5.8 Disease Atlas Preview

The homepage should contain a preview of the interactive Atlas.

Display

Small interactive map.

Selected organizations.

Country markers.

Button

```
Open Full Atlas
```

The preview should encourage exploration without replacing the complete Atlas.

---

# 5.9 Knowledge Hub Preview

Display the latest educational content.

Examples

Recent Articles

Featured Guides

Research Highlights

Technology Spotlights

Each article card includes:

Title

Category

Reading Time

Author

Publication Date

Continue Reading

---

# 5.10 Latest Platform Updates

Recent additions.

Examples

New Diseases

New Organizations

New Articles

New Clinical Trials

Recent Events

This section demonstrates that the platform is actively maintained.

---

# 5.11 Upcoming Events

Display upcoming calendar items.

Examples

Conferences

Rare Disease Days

Workshops

Webinars

Each event card includes:

Date

Title

Location

Register Button

---

# 5.12 Platform Statistics

Display real-time platform statistics.

Examples

Diseases

Organizations

Researchers

Knowledge Articles

Clinical Trials

Genes

Countries

Statistics should update automatically from the database.

---

# 5.13 Call to Action

The homepage should conclude with a strong invitation to participate.

Examples

Join Our Research Community

Contribute Knowledge

Explore the Disease Atlas

Learn About Rare Diseases

Only one primary call-to-action should be visually emphasized.

---

# 5.14 Footer

The footer should remain consistent throughout the platform.

Sections

Quick Links

Platform

Resources

Legal

Social Media

Newsletter

Copyright

Contact Information

The footer should reinforce Society for Rare's identity while providing access to secondary navigation.

---

# Homepage Design Principles

The homepage should communicate:

Scientific credibility.

Professionalism.

Accessibility.

Openness.

Collaboration.

Trust.

Every section should encourage exploration of the broader platform rather than functioning as isolated content.


# 6. Disease Atlas Specification

The Disease Atlas is one of the flagship features of the Society for Rare platform.

It provides an interactive, map-based exploration of the global rare disease research landscape.

Rather than functioning as a simple directory, the Atlas enables users to discover relationships between diseases, organizations, researchers, clinical trials, and geographic regions.

The Atlas should encourage exploration, collaboration, and knowledge discovery.

---

# 6.1 Purpose

The Disease Atlas exists to answer questions such as:

- Which organizations study this disease?
- Which countries are actively conducting research?
- Which hospitals specialize in this condition?
- Which universities have relevant laboratories?
- Where are ongoing clinical trials?
- Which organizations share similar research interests?

The Atlas transforms isolated information into a connected global research network.

---

# 6.2 Objectives

The Disease Atlas should:

- Visualize rare disease research globally.
- Connect diseases with organizations.
- Improve discoverability of research groups.
- Encourage scientific collaboration.
- Support researchers seeking expertise.
- Help patients identify specialist centers.
- Highlight underserved geographic regions.

---

# 6.3 Navigation

Main URL

```
/atlas
```

The Atlas should be accessible directly from the primary navigation bar.

It should also be reachable from:

- Disease Pages
- Organization Pages
- Researcher Profiles
- Search Results

---

# 6.4 Page Layout

```
----------------------------------------------------

Navigation Bar

----------------------------------------------------

Atlas Header

Search Bar

Quick Statistics

----------------------------------------------------

Filter Sidebar

↓

Interactive World Map

↓

Organization Information Panel

----------------------------------------------------

Featured Organizations

Regional Statistics

Recently Added Organizations

----------------------------------------------------

Footer
```

The interactive map should remain the primary visual focus.

---

# 6.5 Atlas Header

The header introduces the Atlas.

Example

```
Global Rare Disease Atlas

Explore organizations, laboratories,
hospitals, universities, and research
centers advancing rare disease research
around the world.
```

Below the heading, display summary statistics.

Example

```
Organizations

Countries

Research Areas

Diseases

Clinical Trials
```

These values should update automatically from the database.

---

# 6.6 Search

A global search bar should appear at the top of the Atlas.

Users should be able to search for:

- Organization Name
- Disease
- Country
- City
- Research Area
- Therapeutic Area

Autocomplete should provide suggestions while typing.

Search should update results without requiring page reloads.

---

# 6.7 Filter Sidebar

The left sidebar contains filtering options.

Filters include:

## Geography

Country

Region

State or Province

City

---

## Organization Type

University

Hospital

Research Institute

Biotechnology Company

Pharmaceutical Company

Patient Advocacy Organization

Government Agency

Non-Profit Organization

Clinical Trial Center

---

## Disease

Users may select one or multiple diseases.

Examples:

LAMA2 Muscular Dystrophy

Pompe Disease

Spinal Muscular Atrophy

Duchenne Muscular Dystrophy

---

## Research Area

Genetics

Gene Therapy

Cell Therapy

Diagnostics

Transcriptomics

Bioinformatics

Drug Discovery

Clinical Research

Precision Medicine

Artificial Intelligence

---

## Clinical Trial Availability

Yes

No

---

## Accepting Collaborations

Yes

No

---

Filters should work together.

Selecting multiple filters should immediately update map results.

---

# 6.8 Interactive Map

The map is the core of the Atlas.

Each organization should appear as a marker.

Markers should cluster automatically when zoomed out.

Users should be able to:

Pan

Zoom

Search

Click markers

Open organization profiles

Reset filters

The map should remain responsive on desktop, tablet, and mobile devices.

---

# 6.9 Marker Design

Different organization types should use different marker icons.

Examples:

University

Hospital

Research Institute

Biotechnology Company

Pharmaceutical Company

Patient Organization

Government Agency

Markers should remain visually simple and accessible.

Color alone should never communicate meaning.

Icons should also differ.

---

# 6.10 Organization Preview Card

Selecting a marker opens an information card.

The preview includes:

Organization Name

Organization Type

Country

City

Primary Research Areas

Associated Diseases

Associated Researchers

Website

View Full Profile

The preview should be lightweight.

Detailed information belongs on the organization profile page.

---

# 6.11 Organization Profile Navigation

Selecting "View Full Profile" opens

```
/organizations/{organization-slug}
```

Every organization should have a permanent URL.

---

# 6.12 Atlas Statistics

Display real-time statistics.

Examples

Organizations

Countries

Research Areas

Researchers

Diseases

Clinical Trials

Recently Added Organizations

Statistics should update dynamically from the database.

---

# 6.13 Featured Organizations

Below the map, display several featured organizations.

Each card contains:

Logo

Organization Name

Country

Research Areas

Diseases

View Profile

Featured organizations may rotate automatically.

---

# 6.14 Geographic Insights

The Atlas should generate simple analytics.

Examples include:

Organizations by Country

Organizations by Continent

Most Studied Diseases

Most Common Research Areas

New Organizations This Month

These visualizations help users understand the global distribution of rare disease research.

---

# 6.15 Disease Integration

Every disease page should link directly to the Atlas.

Example

```
LAMA2 Muscular Dystrophy

↓

View Organizations Working on this Disease

↓

Atlas opens with:

Disease Filter = LAMA2 Muscular Dystrophy
```

The Atlas should preserve filters when opened through internal links.

---

# 6.16 Organization Integration

Organizations should never duplicate information.

Instead, the Atlas reads directly from the Organization Database.

Each marker represents one organization record.

Updating the organization database should automatically update the Atlas.

---

# 6.17 Mobile Experience

On smaller devices:

The map should occupy most of the screen.

Filters collapse into a slide-out panel.

Search remains fixed at the top.

Organization previews open as bottom sheets.

The mobile experience should prioritize usability without sacrificing functionality.

---

# 6.18 Accessibility

The Atlas should support:

Keyboard navigation

Screen readers

High contrast mode

Scalable text

Accessible map controls

Markers should include descriptive labels for assistive technologies.

---

# 6.19 Performance

The Atlas should remain responsive even with thousands of organizations.

Recommendations include:

- Marker clustering
- Lazy loading
- Efficient map rendering
- Database pagination
- Cached geographic queries

The platform should be designed to support future growth without significant performance degradation.

---

# 6.20 Future Enhancements

Future versions of the Atlas may include:

Interactive researcher locations

Clinical trial overlays

Disease prevalence maps

Research funding visualization

Publication density maps

Global collaboration networks

Time-based historical views

Knowledge graph overlays

The architecture should accommodate these enhancements without requiring major redesign.

# 7. Disease Database Specification

The Disease Database is the scientific foundation of the Society for Rare platform.

Unlike a traditional encyclopedia or blog, the Disease Database is a structured biomedical knowledge system.

Every disease exists as a dynamic database object rather than a static webpage.

Disease pages are automatically generated from structured relationships stored within the platform.

The Disease Database serves as the central hub connecting genes, variants, proteins, phenotypes, treatments, clinical trials, organizations, publications, and knowledge resources.

---

# 7.1 Purpose

The Disease Database exists to provide a comprehensive, structured, and evidence-based resource for rare diseases.

It should support:

- Researchers
- Clinicians
- Medical students
- Patients
- Caregivers
- Advocacy organizations
- Biotechnology companies
- Pharmaceutical companies

The database should prioritize scientific accuracy, transparency, and interoperability.

---

# 7.2 Objectives

The Disease Database should:

- Maintain one authoritative record per disease.
- Eliminate duplicated biomedical information.
- Connect diseases with all related biomedical entities.
- Support AI-powered knowledge retrieval.
- Enable semantic search.
- Scale to thousands of diseases.
- Support continuous updates through editorial workflows.

---

# 7.3 Disease as the Core Entity

Within the Society for Rare platform, the disease is the primary biomedical entity.

Every other scientific object connects to one or more diseases.

```
Disease

↓

Genes

↓

Variants

↓

Proteins

↓

Phenotypes

↓

Treatments

↓

Clinical Trials

↓

Organizations

↓

Researchers

↓

Publications
```

Rather than embedding all information inside one page, the Disease Database references connected entities.

This approach creates a normalized biomedical knowledge graph.

---

# 7.4 Disease Directory

Main URL

```
/diseases
```

The Disease Directory provides access to every published disease.

Users should be able to browse by:

- Alphabet
- Disease Category
- Body System
- Inheritance Pattern
- Prevalence
- Age of Onset
- Gene
- Organization
- Country
- Recently Updated

The directory should support both browsing and searching.

---

# 7.5 Disease Cards

Within the Disease Directory, each disease is displayed as a card.

Each card includes:

Disease Name

Alternative Name

Disease Category

Inheritance Pattern

Affected Body System

Short Description

Primary Gene (if applicable)

Status

View Disease

Cards should remain concise while encouraging further exploration.

---

# 7.6 Disease Categories

Diseases should be organized into categories.

Examples include:

Neuromuscular Disorders

Metabolic Disorders

Lysosomal Storage Disorders

Mitochondrial Disorders

Neurological Disorders

Immunological Disorders

Hematological Disorders

Dermatological Disorders

Endocrine Disorders

Cardiovascular Disorders

Respiratory Disorders

Developmental Disorders

Multiple categories may apply to a single disease.

---

# 7.7 Disease Page Generation

Every disease page is generated dynamically.

Example URL

```
/diseases/lama2-muscular-dystrophy
```

Each disease receives a permanent, human-readable URL.

The page should be assembled from multiple database modules rather than stored as one long article.

This allows every section to remain independently updateable.

---

# 7.8 Disease Page Structure

Each disease page should contain the following sections.

```
Overview

Classification

Clinical Features

Genetics

Molecular Biology

Pathophysiology

Diagnosis

Differential Diagnosis

Treatment

Clinical Trials

Organizations

Current Research

Knowledge Hub

References

Related Diseases
```

Sections should only appear when relevant information is available.

---

# 7.9 Overview

The overview provides a concise introduction.

Contents:

Disease Name

Alternative Names

Summary

Disease Category

Inheritance Pattern

Prevalence

Affected Body Systems

Average Age of Onset

Primary Gene(s)

Quick Facts

The overview should allow visitors to understand the disease within a few minutes.

---

# 7.10 Classification

Display standardized biomedical identifiers.

Examples:

ICD-11

OMIM

Orphanet

MONDO

MeSH

UMLS

SNOMED CT

These identifiers improve interoperability with external biomedical resources.

---

# 7.11 Clinical Features

Describe the clinical presentation.

Possible sections include:

Signs

Symptoms

Age of Onset

Disease Progression

Complications

Disease Severity

Natural History

Clinical Variability

Clinical content should be referenced wherever possible.

---

# 7.12 Genetics

The Genetics section summarizes the genetic basis of the disease.

Display:

Associated Genes

Mode of Inheritance

Pathogenic Variants

Chromosomal Location

Gene Function

Inheritance Patterns

Each gene links directly to its dedicated Gene page.

---

# 7.13 Molecular Biology

Summarize the molecular mechanisms underlying disease.

Examples:

Affected Proteins

Biological Pathways

Protein Function

Cellular Processes

Molecular Mechanisms

Pathway Diagrams

Where available, proteins and pathways should link to their own database entries.

---

# 7.14 Pathophysiology

Describe how genetic and molecular changes lead to disease.

Possible topics include:

Cellular Dysfunction

Tissue Changes

Organ Involvement

Disease Mechanisms

Immune Response

Inflammation

Fibrosis

Neurodegeneration

This section should remain evidence-based and understandable for readers with scientific backgrounds.

---

# 7.15 Diagnosis

Diagnostic information may include:

Clinical Evaluation

Laboratory Testing

Genetic Testing

Imaging

Biomarkers

Diagnostic Criteria

Recommended Guidelines

---

# 7.16 Differential Diagnosis

List conditions with similar presentations.

Each related disease links directly to its own Disease page.

This improves navigation and clinical context.

---

# 7.17 Treatment

The treatment section summarizes current management strategies.

Possible categories include:

Supportive Care

Drug Therapy

Gene Therapy

Enzyme Replacement Therapy

Cell Therapy

Dietary Management

Surgical Management

Rehabilitation

Experimental Therapies

Each treatment links to a dedicated Treatment page.

---

# 7.18 Clinical Trials

Display active and completed clinical trials.

Each entry includes:

Trial Title

Phase

Status

Sponsor

Country

Recruitment Status

ClinicalTrials Identifier

Each trial links to its own page where available.

---

# 7.19 Organizations

Display organizations actively working on the disease.

Examples include:

Universities

Hospitals

Research Institutes

Patient Organizations

Biotechnology Companies

Pharmaceutical Companies

Each organization links to its Organization Profile.

---

# 7.20 Current Research

Summarize recent developments.

Possible content includes:

Recent Publications

Emerging Therapies

Novel Biomarkers

Research Highlights

Major Discoveries

Where possible, content should be generated dynamically from linked publications.

---

# 7.21 Knowledge Hub Integration

Related educational resources should appear automatically.

Examples:

Disease Guides

Gene Therapy Articles

Diagnostic Technologies

Bioinformatics Resources

AI Applications

Knowledge Hub articles should never duplicate biomedical database content.

---

# 7.22 References

Every disease page should include a structured references section.

Possible sources include:

PubMed

GeneReviews

OMIM

Orphanet

ClinVar

UniProt

ClinicalTrials.gov

Professional Guidelines

References should be clearly separated from editorial content.

---

# 7.23 Related Diseases

Suggest diseases with biological or clinical similarities.

Examples:

Shared Genes

Shared Pathways

Shared Symptoms

Shared Treatments

Shared Disease Categories

These relationships improve knowledge discovery.

---

# 7.24 Page Principles

Every disease page should be:

Scientifically accurate

Database-driven

Evidence-based

AI-readable

Easy to navigate

Responsive

Accessible

Continuously updateable

The disease page should serve as the definitive entry point into the broader biomedical knowledge graph rather than functioning as an isolated article.


## Automation First

The platform should minimize manual data entry.

Whenever information can be reliably generated from existing data, it should be computed automatically.

Examples include:

- URL slugs
- Geographic coordinates
- Search indexes
- Reading time
- Disease counts
- Organization statistics
- Researcher statistics
- Platform metrics

Manual entry should be reserved only for information that cannot be inferred or generated.

# 8. Organization Database Specification

## 8.1 Purpose

The Organization Database is a structured repository of institutions involved in rare disease research, diagnosis, treatment, education, advocacy, and therapeutic development.

Unlike a simple directory, every organization exists as a first-class database entity that connects to diseases, researchers, publications, projects, clinical trials, and geographic locations.

The Organization Database powers multiple areas of the platform including:

- Disease Atlas
- Disease Pages
- Search
- Research Discovery
- AI Knowledge Graph
- Organization Profiles

---

## 8.2 Objectives

The Organization Database shall:

- Maintain one authoritative record per organization.
- Eliminate duplicate organization entries.
- Support global organization discovery.
- Enable filtering by disease and expertise.
- Integrate directly with the Disease Atlas.
- Connect organizations to all relevant biomedical entities.
- Scale to tens of thousands of organizations.

---

## 8.3 User Stories

### Researcher

"As a researcher, I want to find organizations working on a specific rare disease so that I can identify collaborators."

---

### Clinician

"As a clinician, I want to locate specialist hospitals treating a rare disease."

---

### Patient

"As a patient or caregiver, I want to discover organizations providing support for my condition."

---

### Administrator

"As an administrator, I want to maintain a single organization record that automatically updates every connected page."

---

## 8.4 Business Rules

BR-ORG-001

Every organization shall have one unique database record.

---

BR-ORG-002

Organizations shall never be duplicated.

---

BR-ORG-003

Organizations may be associated with multiple diseases.

---

BR-ORG-004

Organizations may have multiple researchers.

---

BR-ORG-005

Organizations may participate in multiple clinical trials.

---

BR-ORG-006

Deleting an organization shall never delete associated diseases or publications.

Relationships should instead be removed while preserving historical data.

---

## 8.5 Functional Requirements

REQ-ORG-001

The platform shall provide an Organization Directory.

---

REQ-ORG-002

Users shall be able to search organizations by name.

---

REQ-ORG-003

Users shall be able to filter organizations by:

- Country
- City
- Organization Type
- Disease
- Research Area
- Therapeutic Area

---

REQ-ORG-004

Every organization shall have its own profile page.

---

REQ-ORG-005

Organization pages shall be generated dynamically from the database.

---

REQ-ORG-006

Changes to organization data shall automatically update:

- Atlas
- Disease Pages
- Search
- Researcher Profiles
- AI Knowledge Graph

---

## 8.6 Organization Directory

URL

```
/organizations
```

Purpose

Browse every organization in the platform.

Display

Search Bar

↓

Filters

↓

Organization Cards

↓

Pagination

---

Organization Cards include:

Logo

Organization Name

Country

Organization Type

Primary Research Areas

Associated Diseases

View Profile

---

## 8.7 Organization Profile

Example

```
/organizations/indian-institute-of-science
```

Each organization receives a permanent URL.

The page is dynamically generated.

---

## 8.8 Page Structure

Every organization page should contain:

```
Overview

Research Areas

Associated Diseases

Researchers

Projects

Clinical Trials

Publications

Location

Contact Information

Related Organizations
```

---

## 8.9 Overview

Display:

Organization Name

Logo

Type

Description

Country

City

Website

Established Year

Organization Status

Primary Research Areas

---

## 8.10 Research Areas

Display scientific expertise.

Examples include:

Genetics

Gene Therapy

Neurology

Rare Diseases

Transcriptomics

Cell Biology

Drug Discovery

Clinical Research

Bioinformatics

Precision Medicine

Every research area should be searchable.

---

## 8.11 Associated Diseases

Display diseases connected to the organization.

Each disease links directly to its Disease Page.

This relationship is maintained automatically by the database.

---

## 8.12 Researchers

Display public researcher profiles associated with the organization.

Each profile contains:

Photo

Name

Position

Research Interests

Profile Link

Researchers remain independent entities.

Changing an organization should not modify researcher records.

---

## 8.13 Projects

Display current research initiatives.

Each project may contain:

Title

Description

Status

Diseases

Researchers

Publications

---

## 8.14 Clinical Trials

Display linked clinical trials.

Each trial includes:

Title

Phase

Status

Sponsor

Recruitment Status

View Trial

---

## 8.15 Publications

Display publications linked to the organization.

Possible information:

Title

Journal

Year

Authors

DOI

Disease

Every publication links to its Publication Page.

---

## 8.16 Location

Display:

Country

State

City

Address

Interactive Map

Latitude

Longitude

The map integrates directly with the Disease Atlas.

---

## 8.17 Related Organizations

Recommend organizations with similar profiles.

Possible criteria:

Shared Diseases

Shared Research Areas

Same Country

Shared Clinical Trials

Shared Publications

These recommendations should be generated dynamically.

---

## 8.18 Search Integration

Organizations should appear within global search results.

Search results should clearly identify the entity type.

Example

```
Indian Institute of Science

Organization

Bengaluru, India
```

---

## 8.19 Accessibility

Organization pages should support:

Responsive layouts

Keyboard navigation

Screen readers

Accessible maps

Readable typography

---

## 8.20 Future Enhancements

Future versions may include:

Funding Information

Research Grants

Patent Portfolio

International Collaborations

Equipment Directory

Open Positions

Student Opportunities

Laboratory Infrastructure

The architecture should support these additions without requiring redesign.

# 9. Researcher Database Specification

## 9.1 Purpose

The Researcher Database is a public directory of researchers contributing to rare disease research.

Its purpose is to improve discoverability, encourage collaboration, and connect researchers with diseases, organizations, publications, and projects.

Researchers are independent entities within the Society for Rare knowledge graph.

They should not exist only as members of an organization or as authors of publications.

---

## 9.2 Objectives

The Researcher Database shall:

- Maintain one authoritative profile for each researcher.
- Support researcher discovery.
- Connect researchers to diseases, organizations, and publications.
- Encourage scientific collaboration.
- Integrate with the Disease Atlas and Organization Database.
- Scale to thousands of researchers.

---

## 9.3 User Stories

### Researcher

"As a researcher, I want other scientists to discover my work."

---

### Student

"As a student, I want to find experts working on a specific disease."

---

### Clinician

"As a clinician, I want to identify researchers studying emerging therapies."

---

### Administrator

"As an administrator, I want researcher information to update automatically across the platform."

---

## 9.4 Business Rules

BR-RES-001

Each researcher shall have only one profile.

---

BR-RES-002

Researchers may belong to multiple organizations.

---

BR-RES-003

Researchers may work on multiple diseases.

---

BR-RES-004

Researchers may author multiple publications.

---

BR-RES-005

Deleting an organization shall never delete researcher profiles.

Relationships should be updated while preserving researcher records.

---

## 9.5 Functional Requirements

REQ-RES-001

The platform shall provide a searchable Researcher Directory.

---

REQ-RES-002

Users shall be able to search researchers by:

- Name
- Country
- Disease
- Research Area

---

REQ-RES-003

Each researcher shall have a dedicated profile page.

---

REQ-RES-004

Researcher profiles shall be generated dynamically.

---

REQ-RES-005

Changes to researcher data shall automatically update all connected modules.

---

## 9.6 Researcher Directory

URL

```
/researchers
```

Purpose

Browse all public researchers.

Display

Search

↓

Filters

↓

Researcher Cards

↓

Pagination

---

Each card displays:

Profile Photo

Name

Current Position

Primary Organization

Country

Research Interests

View Profile

---

## 9.7 Researcher Profile

Example

```
/researchers/harsha-anand
```

Each profile receives a permanent URL.

---

## 9.8 Profile Structure

Every profile contains:

```
Overview

Current Organization

Research Interests

Associated Diseases

Projects

Publications

Contact Links
```

---

## 9.9 Overview

Display:

Profile Photo

Full Name

Current Position

Current Organization

Country

Short Biography

Public Profile Links

Only publicly available information should be displayed.

---

## 9.10 Research Interests

Display areas such as:

Rare Diseases

Genetics

Molecular Biology

Bioinformatics

Drug Discovery

Clinical Research

Gene Therapy

Precision Medicine

Research interests should be searchable.

---

## 9.11 Associated Diseases

Display diseases linked to the researcher.

Each disease links directly to its Disease Page.

---

## 9.12 Projects

Display publicly visible projects involving the researcher.

Each project includes:

Project Title

Status

Associated Diseases

Collaborators

---

## 9.13 Publications

Display publications associated with the researcher.

Each publication links to its Publication Page.

Display:

Title

Journal

Year

DOI

---

## 9.14 Contact Links

Optional public links may include:

ORCID

LinkedIn

Institution Profile

Personal Website

Email addresses should only be displayed if the researcher explicitly chooses to make them public.

---

## 9.15 Search Integration

Researchers should appear in global search results.

Example

```
Harsha Anand

Researcher

Biomedical Sciences
```

---

## 9.16 Accessibility

Researcher profiles shall support:

Responsive layouts

Keyboard navigation

Screen readers

Accessible typography

---

## 9.17 Future Enhancements

Future versions may include:

Research Metrics

Awards

Conference Presentations

Research Grants

Laboratory Membership

Student Supervision

Collaboration Requests

Research Timeline

The architecture should support these additions without requiring redesign.


# 10. Knowledge Hub Specification

## 10.1 Purpose

The Knowledge Hub is the educational and editorial section of the Society for Rare platform.

Unlike the Disease Database, which stores structured biomedical information, the Knowledge Hub contains long-form articles, educational resources, tutorials, reviews, explainers, and scientific insights.

The Knowledge Hub should serve as the platform's library of biomedical knowledge.

It should educate researchers, clinicians, students, patients, and the general public while complementing, rather than duplicating, the Disease Database.

---

## 10.2 Objectives

The Knowledge Hub shall:

- Publish evidence-based educational content.
- Explain biomedical concepts in an accessible manner.
- Support continuous scientific learning.
- Connect articles to diseases, genes, treatments, and organizations.
- Improve scientific literacy.
- Enhance search engine visibility through high-quality content.

---

## 10.3 User Stories

### Student

"As a student, I want to understand gene therapy before reading about a specific disease."

---

### Researcher

"As a researcher, I want quick access to articles explaining emerging technologies."

---

### Patient

"As a patient, I want reliable educational resources written in understandable language."

---

### Administrator

"As an editor, I want articles to be categorized, searchable, and easy to update."

---

## 10.4 Business Rules

BR-KH-001

Knowledge Hub articles are editorial content.

They are not biomedical database objects.

---

BR-KH-002

Articles may reference diseases, genes, organizations, or treatments.

However, they shall not duplicate detailed information already stored in the Disease Database.

---

BR-KH-003

Every article shall belong to at least one category.

---

BR-KH-004

Articles shall support versioning and editorial review.

---

## 10.5 Functional Requirements

REQ-KH-001

The platform shall provide a searchable Knowledge Hub.

---

REQ-KH-002

Users shall be able to browse articles by category.

---

REQ-KH-003

Users shall be able to search article titles and summaries.

---

REQ-KH-004

Each article shall have a permanent URL.

---

REQ-KH-005

Related diseases and resources shall appear automatically where applicable.

---

## 10.6 Knowledge Hub Homepage

URL

```
/knowledge
```

Purpose

Provide an overview of educational content.

Display

Featured Articles

↓

Categories

↓

Latest Articles

↓

Popular Resources

↓

Search

---

## 10.7 Categories

Suggested categories include:

Rare Diseases

Genetics

Genomics

Transcriptomics

Proteomics

Metabolomics

Bioinformatics

Artificial Intelligence

Drug Discovery

Gene Therapy

Cell Therapy

Clinical Research

Diagnostics

Precision Medicine

Research Methods

Patient Education

Advocacy

Awareness

New categories should be manageable through the Admin Portal.

---

## 10.8 Article Cards

Each article card displays:

Featured Image

Title

Category

Short Summary

Reading Time

Publication Date

Author

Continue Reading

---

## 10.9 Article Structure

Example URL

```
/knowledge/what-is-gene-therapy
```

Each article should follow a consistent layout.

```
Title

Summary

Main Content

Figures

References

Related Diseases

Related Articles

Author

Last Updated
```

---

## 10.10 Related Content

Articles should automatically display related resources.

Examples include:

Related Diseases

Related Genes

Related Treatments

Related Articles

Related Organizations

These relationships should be generated dynamically whenever possible.

---

## 10.11 Search

Knowledge Hub search should support:

Article Title

Category

Author

Keyword

Search results should display:

Title

Summary

Category

Publication Date

Reading Time

---

## 10.12 Author Profiles

Every published article should display its author(s).

Each author links to a public Researcher Profile.

This reinforces transparency and scientific credibility.

---

## 10.13 References

Articles should encourage evidence-based writing.

Where applicable, references should include:

Peer-reviewed publications

Clinical guidelines

Official biomedical databases

Review articles

References should be clearly separated from editorial commentary.

---

## 10.14 Reading Experience

The reading interface should prioritize readability.

Features include:

Responsive typography

Table of contents

Estimated reading time

Figure captions

Reference section

Share buttons

Print-friendly layout

Dark mode compatibility

Distraction-free design

---

## 10.15 Accessibility

The Knowledge Hub shall support:

Keyboard navigation

Screen readers

High-contrast mode

Responsive layouts

Accessible figure descriptions

Semantic HTML

---

## 10.16 Future Enhancements

Future versions may include:

Video explainers

Interactive diagrams

Infographics

Podcasts

Author interviews

Expert commentaries

Journal clubs

Downloadable educational resources

Continuing education modules

The architecture should allow these features to be added without restructuring the Knowledge Hub.


# 11. Global Search Specification

## 11.1 Purpose

The Global Search system is the primary discovery mechanism of the Society for Rare platform.

Rather than searching only webpages, Global Search should search the entire biomedical knowledge graph.

Users should be able to discover diseases, organizations, researchers, genes, publications, treatments, clinical trials, and educational resources from one unified search interface.

Search should feel fast, intelligent, and intuitive.

---

## 11.2 Objectives

The Global Search shall:

- Search every public database.
- Return relevant results within milliseconds.
- Support autocomplete.
- Support fuzzy matching.
- Support scientific terminology.
- Support synonyms and alternative names.
- Rank results intelligently.

---

## 11.3 User Stories

### Student

"I only remember part of a disease name. I want search to help me find it."

---

### Researcher

"I want to search for a gene and immediately discover every related disease."

---

### Clinician

"I want to search a disease abbreviation and immediately find the correct disease."

---

### Patient

"I don't know the medical spelling. Search should still find the correct disease."

---

## 11.4 Business Rules

BR-SEARCH-001

Search shall include every public module.

---

BR-SEARCH-002

Search results shall clearly indicate entity type.

---

BR-SEARCH-003

Alternative names shall be searchable.

---

BR-SEARCH-004

Results shall be ranked by relevance.

---

BR-SEARCH-005

Unpublished content shall never appear in public search.

---

## 11.5 Searchable Entities

The search engine should index:

Diseases

Genes

Variants

Proteins

Phenotypes

Treatments

Drugs

Clinical Trials

Organizations

Researchers

Knowledge Hub Articles

Events

Publications

Projects (Future)

Datasets (Future)

---

## 11.6 Search Locations

Global Search should be available:

Navigation Bar

Homepage

Disease Directory

Organization Directory

Knowledge Hub

Atlas

Search Page

No matter where users are within the platform, search should remain easily accessible.

---

## 11.7 Search Results

Example

```
LAMA2

────────────────────────────

Disease

LAMA2 Muscular Dystrophy

Congenital muscular dystrophy caused
by pathogenic variants in LAMA2.

View Disease →

────────────────────────────

Gene

LAMA2

Laminin Subunit Alpha 2

View Gene →

────────────────────────────

Organization

The Jackson Laboratory

United States

View Organization →

────────────────────────────

Knowledge Article

Understanding Laminin Proteins

Continue Reading →
```

Entity type should always be visible.

---

## 11.8 Autocomplete

Autocomplete should begin after the user enters approximately two or three characters.

Suggestions may include:

Disease Names

Genes

Organizations

Researchers

Knowledge Articles

Each suggestion should include an icon indicating its type.

---

## 11.9 Synonym Support

Search should recognize:

Alternative Disease Names

Historical Names

Abbreviations

Gene Symbols

Common Misspellings

Examples

```
DMD

↓

Duchenne Muscular Dystrophy

--------------------------

ALS

↓

Amyotrophic Lateral Sclerosis

--------------------------

Lou Gehrig Disease

↓

Amyotrophic Lateral Sclerosis
```

The search engine should return the canonical entity regardless of the query.

---

## 11.10 Advanced Search

The platform should provide an Advanced Search interface.

Filters may include:

Entity Type

Country

Disease Category

Research Area

Publication Year

Clinical Trial Status

Organization Type

This interface is intended for power users and researchers.

---

## 11.11 Search Result Cards

Each result card should include:

Entity Icon

Title

Entity Type

Short Description

Highlighted Matching Text

Relevant Metadata

Navigation Button

Cards should remain consistent across all entity types.

---

## 11.12 No Results

If no results are found:

Display:

```
No matching results found.

Suggestions

• Check spelling

• Try another keyword

• Browse Diseases

• Browse Organizations

• Browse Knowledge Hub
```

Helpful alternatives should always be provided.

---

## 11.13 Search Performance

Search should feel instantaneous.

Recommendations include:

Indexed database queries

Cached suggestions

Debounced input

Lazy loading

Incremental result loading

---

## 11.14 Accessibility

Search shall support:

Keyboard navigation

Arrow-key selection

Screen readers

High contrast mode

Accessible focus states

Search should be fully usable without a mouse.

---

## 11.15 Future Enhancements

Future versions may include:

AI-powered semantic search

Natural language queries

Voice search

Image-based search

Knowledge graph exploration

Context-aware recommendations

Conversational AI search

Examples

"What gene causes Pompe disease?"

"Which organizations study LAMA2?"

"Show clinical trials recruiting in India."

The search architecture should support these future capabilities without requiring major redesign.

# 12. Calendar Specification

## 12.1 Purpose

The Calendar provides a centralized schedule of events relevant to the global rare disease community.

It serves as a hub for conferences, awareness campaigns, webinars, workshops, grant deadlines, and Society for Rare activities.

The Calendar should help researchers, clinicians, students, organizations, and the public stay informed about important upcoming events.

---

## 12.2 Objectives

The Calendar shall:

- Display upcoming events.
- Support multiple event categories.
- Allow filtering by event type.
- Connect events with diseases and organizations.
- Encourage participation in the rare disease community.

---

## 12.3 User Stories

### Researcher

"I want to know which rare disease conferences are happening this year."

---

### Student

"I want to discover webinars related to genomics."

---

### Patient

"I want to know when Rare Disease Day is observed."

---

### Administrator

"I want to publish and manage upcoming events."

---

## 12.4 Business Rules

BR-CAL-001

Every event shall have one unique record.

---

BR-CAL-002

Events may be linked to one or more diseases.

---

BR-CAL-003

Events may be linked to organizations.

---

BR-CAL-004

Past events shall remain accessible as an archive.

---

## 12.5 Functional Requirements

REQ-CAL-001

Users shall be able to browse upcoming events.

---

REQ-CAL-002

Users shall be able to search events.

---

REQ-CAL-003

Users shall be able to filter events by:

- Date
- Category
- Country
- Disease
- Organization

---

REQ-CAL-004

Each event shall have a dedicated page.

---

## 12.6 Calendar Homepage

URL

```
/calendar
```

Display:

Upcoming Events

↓

Monthly Calendar

↓

Featured Conferences

↓

Awareness Days

↓

Past Events

---

## 12.7 Event Categories

Supported categories include:

Conferences

Webinars

Workshops

Training Programs

Awareness Campaigns

Research Meetings

Grant Deadlines

Society for Rare Events

Additional categories should be configurable through the Admin Portal.

---

## 12.8 Event Page

Example

```
/calendar/world-rare-disease-day-2027
```

Each event page contains:

Title

Description

Date

Time

Location

Organizer

Associated Diseases

Associated Organizations

Registration Link

Resources

---

## 12.9 Search Integration

Events should appear in Global Search.

Example

```
Rare Disease Day

Event

February 28
```

---

## 12.10 Accessibility

Calendar pages shall support:

Responsive layouts

Keyboard navigation

Screen readers

Accessible date navigation

---

## 12.11 Future Enhancements

Future versions may include:

Google Calendar integration

ICS downloads

Personal reminders

Recurring events

Regional calendars

Virtual event streaming

Speaker profiles

Conference proceedings

# 13. About Us Specification

## 13.1 Purpose

The About Us section introduces Society for Rare as an organization.

Its purpose is to communicate the platform's mission, vision, values, leadership, and research model.

Unlike the Disease Database, the About section focuses on the people and principles behind the platform.

---

## 13.2 Objectives

The About section shall:

- Explain the organization's mission.
- Build trust and credibility.
- Introduce the leadership team.
- Explain the research model.
- Encourage collaboration.
- Support recruitment.

---

## 13.3 Navigation

```
/about
```

Subpages

```
/about/mission

/about/vision

/about/story

/about/team

/about/research-teams

/about/careers

/about/faq
```

---

## 13.4 About Homepage

The About homepage should contain:

Hero

↓

Mission

↓

Vision

↓

Our Story

↓

Core Values

↓

Executive Team

↓

Research Teams

↓

Careers

↓

FAQ

---

## 13.5 Mission

Clearly explain why Society for Rare exists.

The mission statement should be concise, memorable, and science-driven.

---

## 13.6 Vision

Describe the organization's long-term goals.

The vision should inspire confidence while remaining realistic.

---

## 13.7 Our Story

Present the evolution of Society for Rare.

Recommended format:

Timeline

↓

Major Milestones

↓

Future Goals

---

## 13.8 Core Values

Display core organizational values.

Examples:

Scientific Integrity

Open Collaboration

Accessibility

Innovation

Transparency

Patient-Centered Research

Each value should include a short explanation.

---

## 13.9 Executive Team

The Executive Team should be displayed using professional profile cards.

Each card contains:

Profile Photo

Full Name

Position

Short Biography

View Profile

Selecting a card opens a dedicated profile page.

---

## 13.10 Individual Profiles

Example

```
/about/team/harsha-anand
```

Each profile contains:

Profile Photo

Biography

Role

Education

Research Interests

Projects

Public Links

Only information intentionally made public should appear.

---

## 13.11 Research Teams

Display active teams within Society for Rare.

Examples:

Disease Atlas

Knowledge Hub

Bioinformatics

Artificial Intelligence

Clinical Research

Each team page includes:

Overview

Lead

Members

Projects

Current Work

---

## 13.12 Careers

Display opportunities to join Society for Rare.

Examples:

Research Collaborator

Medical Writer

Bioinformatics Researcher

Software Developer

UI/UX Designer

Each opportunity includes:

Role

Description

Requirements

Application Link

---

## 13.13 FAQ

Provide answers to common questions.

Examples:

What is Society for Rare?

How can I contribute?

How are researchers selected?

Is the platform free?

---

## 13.14 Accessibility

The About section shall support:

Responsive layouts

Keyboard navigation

Accessible profile cards

Semantic headings

---

## 13.15 Future Enhancements

Future versions may include:

Scientific Advisory Board

Organizational Structure

Annual Impact Reports

Global Ambassadors

Institutional Partners

Media Kit

Press Releases


# 14. Contact Specification

## 14.1 Purpose

The Contact section provides official communication channels for Society for Rare.

Rather than a generic contact page, it should direct visitors to the appropriate communication pathway based on their needs.

The Contact section should support researchers, clinicians, organizations, patients, industry partners, media representatives, and the general public.

---

## 14.2 Objectives

The Contact section shall:

- Provide a central communication hub.
- Route inquiries efficiently.
- Encourage research collaborations.
- Support technical assistance.
- Allow users to report issues.
- Maintain professional communication.

---

## 14.3 User Stories

### Researcher

"I want to contact Society for Rare regarding a research collaboration."

---

### Organization

"I want to discuss adding our institute to the Disease Atlas."

---

### Patient

"I want to ask where I can find information about a rare disease."

---

### Administrator

"I want inquiries to be categorized automatically."

---

## 14.4 Functional Requirements

REQ-CON-001

Users shall be able to submit inquiries through a contact form.

---

REQ-CON-002

The platform shall categorize incoming messages.

---

REQ-CON-003

Users shall receive confirmation after submission.

---

REQ-CON-004

Administrators shall receive notifications for new submissions.

---

## 14.5 Contact Page

URL

```
/contact
```

Sections

Hero

↓

Contact Form

↓

Contact Categories

↓

Frequently Asked Questions

↓

Social Media

---

## 14.6 Contact Categories

Examples include:

General Inquiry

Research Collaboration

Technical Support

Media Inquiry

Report an Issue

Feedback

Partnership Proposal

Each category may be routed differently through the Admin Portal.

---

## 14.7 Contact Form

Fields

Name

Email

Organization (Optional)

Country (Optional)

Category

Subject

Message

Submit

Spam protection should be implemented.

---

## 14.8 Confirmation

After successful submission:

Display

```
Thank you.

Your message has been received.

A member of the Society for Rare team will respond as soon as possible.
```

---

## 14.9 Accessibility

The contact form shall support:

Keyboard navigation

Screen readers

Accessible validation

Responsive layouts

---

## 14.10 Future Enhancements

Future versions may include:

Live Chat

Support Tickets

Community Forum

Help Centre

Knowledge Base

AI Assistant


# PART II
# Private Platform

The Private Platform provides secure access to researchers, editors, reviewers, and administrators responsible for creating and maintaining Society for Rare.

Unlike the public website, authenticated users can contribute scientific content, manage diseases, review submissions, and administer the platform.

All authenticated functionality shall operate through role-based access control (RBAC).

---

# 15. Authentication & User Management

## 15.1 Purpose

Authentication ensures that only approved users can access protected areas of the platform.

The platform does not support anonymous editing.

Every contribution must be attributable to a verified user.

---

## 15.2 Objectives

The authentication system shall:

- Verify user identity.
- Protect private resources.
- Support role-based permissions.
- Maintain auditability.
- Provide a simple login experience.

---

## 15.3 Authentication Method

Version 1 shall use:

Google Sign-In

No username/password authentication will be implemented.

This simplifies onboarding while improving security.

Future versions may support additional authentication providers.

---

## 15.4 Registration Workflow

The platform shall not support unrestricted self-registration.

Instead, registration follows an approval workflow.

```
User

↓

Google Sign-In

↓

Application Submitted

↓

Administrator Review

↓

Approved

↓

Researcher Portal Access
```

Users cannot access the Researcher Portal until approved.

---

## 15.5 User Roles

The platform shall support multiple user roles.

### Public Visitor

Can browse public content.

Cannot edit.

---

### Researcher

Can create and edit assigned content.

Cannot publish.

---

### Reviewer

Can review submitted content.

Can request revisions.

Cannot change system settings.

---

### Administrator

Full platform management.

Can approve publication.

Manage users.

Manage organizations.

Manage settings.

---

## 15.6 User Profile

Every authenticated user has a profile.

Fields include:

Full Name

Profile Photo

Email

Institution

Country

Role

Status

Date Joined

Assigned Diseases

Biography

Research Interests

Public visibility should be configurable.

---

## 15.7 Account Status

Possible statuses:

Pending

Approved

Suspended

Inactive

Rejected

Users with Pending status cannot access the portal.

---

## 15.8 Session Management

Authenticated sessions should:

Expire securely.

Support logout.

Support multiple devices.

Use secure cookies.

Protect against session hijacking.

---

## 15.9 Security Requirements

REQ-AUTH-001

Google authentication shall be mandatory.

---

REQ-AUTH-002

Every action shall be linked to an authenticated user.

---

REQ-AUTH-003

Protected routes shall require authorization.

---

REQ-AUTH-004

Unauthorized users shall never access private content.

---

REQ-AUTH-005

Sensitive actions shall be logged.

---

## 15.10 Future Enhancements

Future versions may support:

ORCID Login

Microsoft Login

Institutional SSO

Two-Factor Authentication

API Tokens

Developer Access

Single Sign-On

The authentication architecture should be modular enough to support additional providers without significant redesign.

# 16. Researcher Portal Specification

## 16.1 Purpose

The Researcher Portal is the private workspace for approved researchers contributing to the Society for Rare platform.

Unlike the public website, the Researcher Portal allows authenticated users to create, edit, manage, and submit scientific content for editorial review.

The portal should provide a clean, distraction-free environment focused on scientific writing and collaboration.

Researchers should never interact directly with the underlying database.

Instead, they work through structured forms and editors that generate normalized data behind the scenes.

---

## 16.2 Objectives

The Researcher Portal shall:

- Provide a secure workspace for contributors.
- Simplify scientific content creation.
- Track assigned work.
- Support draft management.
- Enable structured disease editing.
- Support editorial review.
- Maintain complete revision history.

---

## 16.3 User Stories

### Researcher

"I want to see the diseases assigned to me."

---

"I want to continue editing a draft."

---

"I want to submit my work for review."

---

"I want to see whether my submission has been approved."

---

## 16.4 Dashboard

After login, researchers arrive at:

```
/portal
```

The dashboard provides an overview of their work.

Layout

```
Welcome

↓

My Assigned Diseases

↓

Drafts

↓

Submitted for Review

↓

Recently Published

↓

My Profile
```

The dashboard should immediately communicate progress and outstanding tasks.

---

## 16.5 Navigation

The portal navigation should remain consistent.

```
Dashboard

My Diseases

Drafts

Submissions

Knowledge Articles

Media

Profile
```

The navigation should remain separate from the public website navigation.

---

## 16.6 My Diseases

## 16.6 My Disease Assignments

Researchers work as members of assigned research groups.

Each group is responsible for one or more diseases.

Researchers do not receive individual disease assignments.

Instead, they access diseases through their assigned group.

Each disease card displays:

Disease Name

Research Group

Group Members

Current Status

Last Edited

Continue Editing

Example

```
LAMA2 Muscular Dystrophy

Research Group 2

Members

• Alice
• Bob
• Charlie
• David

Status

In Progress
```

---

## 16.7 Disease Workspace

## 16.7 Collaborative Disease Workspace

Each assigned disease has a single collaborative workspace shared by all members of the research group.

The workspace is divided into structured sections.

Example

```
Overview

Classification

Clinical Features

Genetics

Diagnosis

Treatment

Organizations

References
```

Every member of the research group may edit any section of the disease while it remains in Draft status.

All changes are automatically recorded in the version history.

The workspace should clearly indicate:

- Who last edited the disease
- When it was last modified
- Current workflow status
- Number of pending changes
---

## 16.8 Auto Save

Changes should save automatically.

Requirements

REQ-RP-001

Drafts shall auto-save periodically.

---

REQ-RP-002

Researchers shall not lose work due to accidental refreshes.

---

REQ-RP-003

Each save creates a new revision.

---

## 16.9 Draft Management

Researchers may maintain multiple drafts.

Possible states

Draft

In Progress

Ready for Review

Returned for Revision

Published

Drafts remain editable until submitted.

---

## 16.10 Submission Workflow

When editing is complete:

```
Draft

↓

Submit for Review

↓

Locked

↓

Reviewer Assessment

↓

Decision
```

Once submitted, editing is disabled until the reviewer responds.

---

## 16.11 Returned Revisions

If revisions are requested:

The researcher receives reviewer comments.

The draft becomes editable again.

Changes can then be resubmitted.

Previous versions remain archived.

---

## 16.12 Knowledge Articles

Researchers may also create Knowledge Hub articles.

The editing experience should remain similar to disease editing while supporting long-form content.

Articles follow the same review workflow.

---

## 16.13 Media Library

Researchers may upload:

Figures

Tables

Illustrations

Supplementary Files

Uploads remain linked to the disease or article.

Unused media should not appear publicly.

---

## 16.14 Profile

Researchers may edit:

Biography

Research Interests

Institution

Public Links

Profile Photo

Changes requiring verification may require administrator approval.

---

## 16.15 Accessibility

The portal shall support:

Keyboard shortcuts

Responsive layouts

Autosave indicators

Accessible forms

Screen readers

Long editing sessions without performance degradation.

---

## 16.16 Future Enhancements

Future versions may include:

Collaborative editing

Real-time commenting

Reference manager integration

ORCID synchronization

Publication import

Citation generation

Markdown support

Offline editing

The architecture should support these capabilities without redesigning the portal.


# 17. Editorial Workflow Specification

## 17.1 Purpose

The Editorial Workflow manages the lifecycle of all scientific content published on the Society for Rare platform.

Its purpose is to ensure that every disease page, knowledge article, and database entry undergoes structured review before becoming publicly accessible.

The workflow emphasizes scientific accuracy, accountability, transparency, and version control.

No content should bypass the editorial process.

---

## 17.2 Objectives

The Editorial Workflow shall:

- Ensure scientific quality.
- Standardize content review.
- Maintain accountability.
- Track every revision.
- Prevent accidental publication.
- Support collaborative research groups.
- Preserve historical versions.

---

## 17.3 Workflow Overview

Every piece of content follows the same workflow.

```
Assignment

↓

Draft

↓

Internal Group Review

↓

Submit

↓

Editorial Review

↓

Revision Required
        OR
Approved

↓

Publish

↓

Future Updates
```

The workflow should remain consistent across diseases and Knowledge Hub articles.

---

## 17.4 Workflow States

Each submission shall have one of the following states.

Draft

Content is actively being developed.

Visible only to the assigned research group.

---

Submitted

The research group has completed the draft.

Editing is temporarily locked.

Waiting for editorial review.

---

Revision Required

Editors have requested changes.

Editing becomes available again.

Reviewer comments remain visible.

---

Approved

Editorial review has been completed.

The submission is ready for publication.

---

Published

The content becomes publicly accessible.

Future edits create a new draft rather than modifying the published version directly.

---

Archived

Older versions remain available internally for auditing purposes.

---

## 17.5 Research Group Responsibilities

Research groups are responsible for:

Scientific literature review

Writing content

Adding references

Uploading figures

Completing assigned diseases

Submitting completed drafts

Research groups cannot publish content directly.

---

## 17.6 Editorial Responsibilities

Editors are responsible for:

Scientific accuracy

Formatting

Consistency

Completeness

Reference verification

Editorial quality

Editors may:

Approve

Reject

Request Revision

Editors should provide constructive feedback whenever revisions are requested.

---

## 17.7 Reviewer Comments

Reviewers may attach comments to:

Entire disease

Specific section

Specific paragraph

Specific figure

Specific reference

Each comment includes:

Reviewer

Timestamp

Comment

Status

Resolved / Unresolved

---

## 17.8 Revision Cycle

If revisions are requested:

```
Submitted

↓

Revision Required

↓

Group Editing

↓

Resubmit

↓

Editorial Review
```

This cycle continues until approval.

---

## 17.9 Publishing

Only administrators may publish approved content.

Publishing automatically:

Updates the Disease Page

Updates Search

Updates Atlas links

Updates Knowledge Graph

Updates Last Modified Date

Creates a permanent version

---

## 17.10 Updating Published Content

Published pages are never edited directly.

Instead:

```
Published

↓

Create New Draft

↓

Edit

↓

Review

↓

Publish New Version
```

The public always sees the latest approved version.

---

## 17.11 Version History

Every saved version should include:

Version Number

Author

Research Group

Date

Summary of Changes

Workflow Status

Versions should never be deleted.

---

## 17.12 Audit Trail

Every important action should be recorded.

Examples:

Created Draft

Edited Disease

Uploaded Figure

Submitted Draft

Requested Revision

Approved Submission

Published Version

These records improve accountability and transparency.

---

## 17.13 Functional Requirements

REQ-ED-001

Every submission shall follow the editorial workflow.

---

REQ-ED-002

Only approved users may submit content.

---

REQ-ED-003

Only editors may approve submissions.

---

REQ-ED-004

Only administrators may publish content.

---

REQ-ED-005

Every revision shall be preserved.

---

REQ-ED-006

Every workflow action shall be logged.

---

## 17.14 Future Enhancements

Future versions may include:

Multiple reviewers

Blind peer review

Reviewer assignment

Editorial dashboards

Quality scoring

Reference validation

AI-assisted proofreading

Automated citation checking

The workflow architecture should support these capabilities without requiring major redesign.

# 18. Admin Portal Specification

## 18.1 Purpose

The Admin Portal is the administrative control center of the Society for Rare platform.

It provides administrators with the tools required to manage users, research groups, diseases, organizations, knowledge articles, media, platform content, and system settings.

The Admin Portal is not publicly accessible.

All administrative actions must be authenticated, authorized, and recorded.

---

## 18.2 Objectives

The Admin Portal shall:

- Manage platform content.
- Manage users and permissions.
- Review and publish submissions.
- Maintain biomedical data quality.
- Monitor platform activity.
- Support long-term platform administration.

---

## 18.3 Access Control

Only users with Administrator privileges may access:

```
/admin
```

Unauthorized users attempting to access the Admin Portal shall receive an Access Denied page.

---

## 18.4 Dashboard

The dashboard provides a high-level overview of the platform.

Layout

```
-------------------------------------------------

Dashboard

-------------------------------------------------

Pending Reviews

Published Diseases

Knowledge Articles

Organizations

Researchers

-------------------------------------------------

Recent Activity

-------------------------------------------------

Quick Actions

-------------------------------------------------
```

The dashboard should prioritize tasks requiring administrator attention.

---

## 18.5 Navigation

The Admin Portal navigation should remain consistent throughout the platform.

```
Dashboard

Disease Management

Research Groups

Researcher Management

Organization Management

Knowledge Hub

Calendar

Media Library

Analytics

Settings
```

The navigation should be optimized for desktop use.

---

# 18.6 Disease Management

Purpose

Manage all diseases within the platform.

Display

Search

↓

Filters

↓

Disease Table

↓

Bulk Actions

Each disease displays:

Disease Name

Category

Assigned Research Group

Workflow Status

Last Updated

Published Version

Actions

Administrators may:

View

Assign

Review

Approve

Archive

---

## Disease Filters

Filter by:

Status

Category

Research Group

Reviewer

Recently Updated

Alphabetical

---

## Disease Actions

Administrators may:

Assign Research Groups

Change Workflow Status

View Revision History

Compare Versions

Publish

Archive

No disease should ever be permanently deleted.

---

# 18.7 Research Group Management

Purpose

Manage research teams.

Each research group contains:

Group Name

Group Leader

Members

Assigned Diseases

Progress

Administrators may:

Create Groups

Add Members

Remove Members

Assign Diseases

Archive Groups

Researchers may belong to only one active research group unless explicitly approved.

---

# 18.8 Researcher Management

Display

Profile

Institution

Country

Role

Status

Research Group

Date Joined

Actions

Administrators may:

Approve Applications

Suspend Accounts

Change Roles

Assign Groups

Reset Access

Deactivate Accounts

---

# 18.9 Organization Management

Purpose

Manage every organization appearing within the Atlas.

Display

Organization Name

Country

Type

Research Areas

Associated Diseases

Status

Administrators may:

Create

Edit

Archive

Merge Duplicate Organizations

Duplicate organization records should never exist.

---

# 18.10 Knowledge Hub Management

Manage educational articles.

Display

Title

Category

Author

Status

Last Updated

Actions

Administrators may:

Review

Approve

Publish

Archive

Feature Articles

Assign Categories

---

# 18.11 Calendar Management

Administrators manage:

Events

Webinars

Conferences

Awareness Days

Society Events

Each event follows:

Draft

Review

Published

Archived

---

# 18.12 Media Library

The Media Library stores all uploaded assets.

Supported assets include:

Images

Figures

Tables

Documents

Icons

Illustrations

Each media item stores:

Title

File Type

Size

Uploader

Upload Date

Linked Diseases

Linked Articles

Unused files should be identifiable.

---

# 18.13 Analytics Dashboard

The Admin Portal should display platform statistics.

Examples:

Published Diseases

Organizations

Knowledge Articles

Researchers

Countries

Search Activity

Recent Updates

Analytics should assist administrators in monitoring platform growth.

---

# 18.14 System Settings

Administrators may configure:

Platform Name

Homepage Content

Navigation

Knowledge Categories

Disease Categories

User Roles

Search Settings

Maintenance Mode

These settings should not require code changes.

---

# 18.15 Audit Logs

Every important administrative action should be recorded.

Examples include:

User Approved

Role Changed

Disease Published

Organization Updated

Article Archived

Settings Modified

Each log entry contains:

Timestamp

Administrator

Action

Affected Entity

Details

Audit logs should never be editable.

---

# 18.16 Functional Requirements

REQ-ADM-001

Only administrators shall access the Admin Portal.

---

REQ-ADM-002

Every administrative action shall be authenticated.

---

REQ-ADM-003

Every administrative action shall be logged.

---

REQ-ADM-004

Administrators shall be able to review all pending submissions.

---

REQ-ADM-005

Administrators shall be able to manage users, research groups, organizations, and platform content.

---

REQ-ADM-006

Administrators shall be able to publish approved content.

---

REQ-ADM-007

The Admin Portal shall support searching and filtering across all managed entities.

---

## 18.17 Future Enhancements

Future versions may include:

Bulk Import Tools

AI-assisted Content Review

Duplicate Detection

Automated Quality Checks

Publication Scheduling

Content Health Dashboard

Research Metrics

Platform Backups

API Management

The architecture should support these capabilities without major redesign.

# 19. Version History & Audit Logs Specification

## 19.1 Purpose

The Version History and Audit Log system provides transparency, accountability, and traceability for all changes made within the Society for Rare platform.

Every meaningful modification to diseases, organizations, knowledge articles, and platform settings should be recorded.

The system ensures that previous versions can always be reviewed and restored if necessary.

---

## 19.2 Objectives

The Version History system shall:

- Preserve every published revision.
- Record significant edits.
- Support accountability.
- Enable rollback when required.
- Maintain a permanent audit trail.
- Improve editorial transparency.

---

## 19.3 Scope

Version history applies to:

Diseases

Knowledge Articles

Organizations

Calendar Events

User Profiles

Platform Settings

Future database entities should automatically inherit version tracking.

---

## 19.4 Business Rules

BR-VH-001

Published versions shall never be permanently deleted.

---

BR-VH-002

Every published revision receives a unique version number.

---

BR-VH-003

Every modification records the responsible user.

---

BR-VH-004

Rollback creates a new version rather than replacing history.

---

## 19.5 Version Information

Each version stores:

Version Number

Entity

Author

Research Group

Created Date

Published Date

Summary of Changes

Workflow Status

---

Example

```
Version 1.0

Published

2027-02-10

Initial publication
```

---

```
Version 1.1

Published

2027-05-02

Updated treatment section
```

---

## 19.6 Version Comparison

Administrators should be able to compare two versions.

Differences should highlight:

Added Content

Removed Content

Modified Content

Updated References

Changed Metadata

This comparison assists during editorial review.

---

## 19.7 Rollback

Administrators may restore a previous version.

Example

```
Version 1.0

↓

Version 1.1

↓

Version 1.2

↓

Restore Version 1.0

↓

Version 1.3
```

The original version history remains intact.

---

## 19.8 Audit Logs

The audit log records important platform activity.

Examples include:

User Login

User Approval

Disease Created

Disease Updated

Disease Published

Knowledge Article Published

Organization Updated

Research Group Assigned

Role Changed

System Setting Updated

---

## 19.9 Audit Entry

Each entry stores:

Timestamp

User

Role

Action

Entity

Entity ID

Description

IP Address (Optional)

---

Example

```
2027-02-18

Harsha Anand

Administrator

Published

LAMA2 Muscular Dystrophy

Version 1.0
```

---

## 19.10 Search

Administrators should be able to search audit logs by:

Date

User

Action

Entity Type

Entity Name

---

## 19.11 Security

Audit logs shall:

Be read-only.

Never be edited manually.

Never be deleted through the application.

Only authorized administrators may access audit logs.

---

## 19.12 Functional Requirements

REQ-AUD-001

Every significant platform action shall be logged.

---

REQ-AUD-002

Every published entity shall maintain version history.

---

REQ-AUD-003

Administrators shall be able to compare versions.

---

REQ-AUD-004

Administrators shall be able to restore previous versions.

---

REQ-AUD-005

The platform shall preserve all historical records.

---

## 19.13 Future Enhancements

Future versions may include:

Visual difference viewer

Reference change tracking

Automated change summaries

Exportable audit reports

Digital signatures

Immutable audit storage

The architecture should support these features without requiring redesign.


# PART III

# Data Architecture

The Society for Rare platform is built upon a normalized biomedical data architecture.

Unlike traditional websites where information is stored independently on each page, Society for Rare stores every biomedical entity exactly once and connects related entities through defined relationships.

This architecture ensures consistency, scalability, maintainability, and future compatibility with artificial intelligence systems.

The database should function as a biomedical knowledge graph rather than a collection of static webpages.

---

# 20. Data Architecture Overview

## 20.1 Purpose

The Data Architecture defines how biomedical knowledge is stored, organized, and related throughout the Society for Rare platform.

It provides a single source of truth for all scientific information while allowing multiple modules of the platform to reuse the same data.

Every public page, search result, atlas entry, and researcher workspace should retrieve information from this centralized data model.

---

## 20.2 Design Principles

The database shall be designed according to the following principles.

### Single Source of Truth

Every real-world entity shall exist only once.

Examples include:

* Disease
* Gene
* Protein
* Variant
* Drug
* Organization
* Publication
* Clinical Trial

Information should never be duplicated across multiple tables.

---

### Normalization

Data shall be normalized to reduce redundancy.

For example:

A research laboratory studying ten diseases should exist as one Organization record linked to ten Disease records, rather than being duplicated ten times.

Likewise, a gene associated with multiple diseases should exist once and be linked through relationships.

---

### Modular Data Collection

Although contributors collect information using standardized modules, these modules do not directly correspond to database tables.

Instead, each module populates one or more normalized entities within the database.

This separation allows contributors to work efficiently while maintaining a scalable backend architecture.

---

### Extensibility

The architecture shall support future expansion without requiring major redesign.

New biomedical entities should be added through relationships rather than structural changes to existing entities.

---

### AI Readiness

The database shall support:

* Semantic search
* Knowledge graph construction
* AI-assisted content generation
* Retrieval-Augmented Generation (RAG)
* Biomedical relationship discovery

Every entity should be identifiable through stable internal identifiers and well-defined relationships.

---

## 20.3 Disease Data Collection Framework

Scientific information for each disease shall be collected using a standardized six-module framework.

This framework is designed for contributor workflow and should not be interpreted as the underlying database schema.

Each completed module populates one or more normalized database entities.

---

### Module 1 — Disease Identity & Molecular Information

Purpose

Capture the core identity and molecular characteristics of the disease.

Primary topics include:

* Disease identifiers
* Synonyms
* Disease classification
* Inheritance
* Genes
* Proteins
* Variants
* Biological pathways
* Gene Ontology
* Structural biology
* Molecular mechanisms

---

### Module 2 — Clinical Phenotype & Natural History

Purpose

Capture the clinical presentation of the disease.

Primary topics include:

* Age of onset
* Clinical features
* Organ systems affected
* Disease progression
* Severity
* Complications
* Comorbidities
* Quality of life
* Mortality
* Natural history

---

### Module 3 — Diagnostics & Biomarkers

Purpose

Document the complete diagnostic landscape.

Primary topics include:

* Diagnostic criteria
* Laboratory tests
* Biomarkers
* Imaging
* Genetic testing
* Differential diagnosis
* Newborn screening
* Carrier screening
* Prenatal diagnosis
* Functional assays

---

### Module 4 — Treatment Landscape

Purpose

Document available and emerging therapies.

Primary topics include:

* Standard treatments
* Supportive care
* Gene therapy
* Cell therapy
* Clinical trials
* Investigational drugs
* Regulatory approvals
* Accessibility
* Treatment guidelines

---

### Module 5 — Research Ecosystem

Purpose

Map the global scientific community working on the disease.

Primary topics include:

* Academic laboratories
* Universities
* Research institutes
* Hospitals
* Biotechnology companies
* Pharmaceutical companies
* Clinical trial centres

Organizations may be associated with multiple diseases.

---

### Module 6 — Community & Support Network

Purpose

Document organizations supporting patients and families.

Primary topics include:

* NGOs
* Patient advocacy groups
* Foundations
* National organizations
* International networks
* Community resources

Organizations may support multiple diseases.

---

## 20.4 Separation of Workflow and Database

The contributor workflow and the database architecture are intentionally separated.

Researchers interact with six structured collection modules.

The platform transforms this information into normalized entities and relationships behind the scenes.

Contributors should never need to understand the underlying database structure.

This abstraction simplifies data entry while preserving database quality.

---

## 20.5 Core Biomedical Entities

The platform is centered around a set of reusable biomedical entities.

Core entities include:

* Disease
* Gene
* Variant
* Protein
* Pathway
* Phenotype
* Biomarker
* Diagnostic Test
* Treatment
* Drug
* Clinical Trial
* Publication
* Organization
* Research Group
* Knowledge Article

Additional entities may be introduced in future versions without redesigning the existing architecture.

---

## 20.6 Relationship-Driven Architecture

Entities should be connected through explicit relationships rather than duplicated information.

Examples include:

Disease ↔ Gene

Disease ↔ Phenotype

Disease ↔ Treatment

Disease ↔ Organization

Disease ↔ Publication

Drug ↔ Clinical Trial

Gene ↔ Protein

Protein ↔ Pathway

Organization ↔ Clinical Trial

This relationship-driven model forms the foundation of the Society for Rare biomedical knowledge graph.

---

## 20.7 Versioning

Every major entity should support:

* Version history
* Editorial workflow
* Author attribution
* Last modified date
* Publication status

Versioning shall be handled consistently across all entities.

---

## 20.8 Future Expansion

The data architecture should be capable of supporting future modules including:

* Multi-omics datasets
* Transcriptomics
* Proteomics
* Metabolomics
* Single-cell sequencing
* Animal models
* Clinical registries
* AI-generated evidence summaries
* Precision medicine decision support

These capabilities should integrate through additional entities and relationships rather than requiring redesign of the existing architecture.
# 21. Disease Entity Specification

## 21.1 Purpose

The Disease entity is the primary biomedical entity within the Society for Rare platform.

Every disease represents a unique biomedical condition and serves as the central node connecting all related scientific information.

All other biomedical entities—including genes, variants, proteins, treatments, organizations, publications, and clinical trials—are associated with one or more Disease entities.

The Disease entity functions as the foundation of the biomedical knowledge graph.

---

## 21.2 Objectives

The Disease entity shall:

* Represent one unique disease.
* Maintain a single authoritative record.
* Support standardized biomedical identifiers.
* Connect to all related biomedical entities.
* Support AI-ready structured knowledge.
* Remain independent of presentation and user interface.

---

## 21.3 Entity Principles

Each disease shall exist exactly once.

Duplicate disease records shall never exist.

Relationships should always reference the Disease entity rather than copying disease information into other entities.

---

## 21.4 Core Identity

Each Disease shall contain core identifying information.

Examples include:

* Internal Disease ID
* Official Disease Name
* Preferred Display Name
* Alternative Names
* Disease Slug
* Short Description
* Long Description

The Disease ID is immutable.

The slug is generated automatically.

---

## 21.5 Biomedical Classification

Each disease may include standardized identifiers.

Examples include:

* Orphanet ID
* OMIM ID
* ICD-10
* ICD-11
* MeSH
* MONDO
* UMLS
* SNOMED CT

These identifiers improve interoperability with external biomedical databases.

---

## 21.6 Disease Classification

Each disease should support structured classification.

Examples include:

Disease Category

Parent Disease

Body Systems

Disease Type

Inheritance Pattern

Age of Onset

Disease Status

Multiple classifications may apply where appropriate.

---

## 21.7 Scientific Summary

Each disease should maintain a concise scientific overview.

Examples include:

Overview

Disease Mechanism

Primary Pathology

Natural History

Clinical Summary

This information should be human-readable while remaining scientifically accurate.

---

## 21.8 Relationships

A Disease may be associated with:

Genes

Variants

Proteins

Pathways

Phenotypes

Diagnostic Tests

Biomarkers

Treatments

Drugs

Clinical Trials

Organizations

Researchers

Knowledge Articles

Publications

Events

These relationships should be maintained through linking entities rather than duplicated fields.

---

## 21.9 Editorial Metadata

Every disease record shall contain editorial information.

Examples include:

Publication Status

Assigned Research Group

Current Version

Created By

Reviewed By

Approved By

Created Date

Last Updated

Published Date

This information supports the editorial workflow.

---

## 21.10 Search Metadata

Each disease should maintain metadata used by the search engine.

Examples include:

Search Keywords

Alternative Names

Abbreviations

Synonyms

Popular Search Terms

Search metadata should be automatically indexed.

---

## 21.11 Atlas Integration

Disease entities shall integrate directly with the Disease Atlas.

Each disease should automatically retrieve:

Associated Organizations

Countries

Research Centers

Clinical Trial Locations

The Atlas should never duplicate disease information.

---

## 21.12 AI Integration

The Disease entity should support future AI capabilities.

Examples include:

Semantic Retrieval

Knowledge Graph Queries

Evidence Summarization

Question Answering

Relationship Discovery

AI-generated summaries should always reference the structured Disease entity.

---

## 21.13 Functional Requirements

REQ-DIS-001

Every disease shall have one unique identifier.

---

REQ-DIS-002

Disease names shall be unique.

---

REQ-DIS-003

Disease records shall support multiple external biomedical identifiers.

---

REQ-DIS-004

Disease records shall support multiple relationships with other biomedical entities.

---

REQ-DIS-005

Disease records shall participate in version control and editorial workflows.

---

REQ-DIS-006

Disease records shall be searchable through the Global Search system.

---

## 21.14 Future Enhancements

Future versions may support:

Disease similarity scoring

AI-generated disease summaries

Disease timelines

Interactive molecular pathways

Genotype–phenotype visualizations

Omics integration

Patient registry integration

The Disease entity should remain extensible without structural redesign.

