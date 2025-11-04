# Innovation Lifecycle Manager - Quick Reference

This document provides a quick overview of key concepts for easy reference during development and use.

## Initiative Lifecycle Stages (8 stages)

| # | Stage | Duration | Key Activities | Approver Level |
|---|-------|----------|----------------|----------------|
| 1 | **Ideation** | Ongoing | Idea submission, initial review | Innovation Committee |
| 2 | **Assessment** | 2-4 weeks | Feasibility analysis, business case | Innovation Committee + Dept Head |
| 3 | **POV** | 4-8 weeks | Value validation, customer research | Innovation Committee + BU Leader |
| 4 | **Prototype** | 1-3 months | Build prototype, user testing | Innovation Committee + Tech Leadership |
| 5 | **POC** | 2-4 months | Technical validation, go/no-go | Innovation Committee + CTO/COO |
| 6 | **MVP** | 3-6 months | Pilot deployment, iterate | Product Committee + Exec Sponsor |
| 7 | **Product/Scale** | Ongoing | Full rollout, scaling | Executive Leadership |
| 8 | **Sustained** | Ongoing | Optimization, maintenance | Product Management |

## Initiative Status Types

### Active Statuses
- 🟢 **On Track** - Progressing as planned
- 🟡 **At Risk** - Challenges present, needs attention
- 🟠 **Blocked** - Cannot progress, needs intervention
- ⏸️ **On Hold** - Temporarily paused

### Terminal Statuses
- ✅ **Completed/Rolled Out** - Successfully deployed
- ❌ **Cancelled** - Initiative terminated
- 🔄 **Merged** - Consolidated with another initiative
- 📦 **Archived** - Historical record only

## Core Initiative Fields

### Required at Creation
- Title
- Description
- Submitter (auto)
- Business Unit
- Innovation Type
- Strategic Alignment
- Problem Statement
- Target Customer

### Added During Progression
- Initiative Owner
- Team Members
- Estimated Effort
- Team Size
- Expected Business Impact
- Success Criteria
- Risk Assessment
- Dependencies
- Target Completion Date
- Custom KPIs

## Innovation Types

1. New Product/Service
2. Process Improvement
3. Technology Innovation
4. Business Model Innovation
5. Customer Experience Enhancement
6. Cost Reduction
7. Other

## User Roles & Key Permissions

| Role | Create | Edit Own | Approve Stages | View Analytics | Admin Functions |
|------|--------|----------|----------------|----------------|-----------------|
| Employee | ✅ | ✅ | ❌ | Limited | ❌ |
| Initiative Owner | ✅ | ✅ | ❌ | Own initiatives | ❌ |
| Approver | ✅ | ✅ | ✅ | Pending queue | ❌ |
| Dept Head | ✅ | ✅ | ✅ | Department | ❌ |
| Executive | ✅ | ✅ | Override | All | ❌ |
| Administrator | ✅ | ✅ | ✅ | All | ✅ |

## Key Metrics Tracked

### Business Impact
- Revenue impact (projected/actual)
- Cost savings (projected/actual)
- Customer acquisition/retention
- Market share

### Innovation Velocity
- Time in each stage
- Conversion rates between stages
- Pipeline throughput
- Bottleneck identification

### Engagement
- Ideas submitted per period
- Employee participation rate
- Cross-functional collaboration
- Idea-to-production conversion

## Categorization Dimensions

1. **Business Unit/Department** (single select, required)
2. **Innovation Type** (single select, required)
3. **Strategic Pillar** (multi-select, optional)
4. **Tags** (multi-select, free-form, optional)

## Collaboration Features

- ✅ Comments with threading and @mentions
- ✅ File attachments (50MB/file, 500MB/initiative)
- ✅ Complete activity history and audit trail
- ✅ Email and in-app notifications
- ✅ Status updates (bi-weekly minimum)

## Reporting Capabilities

1. **Executive Dashboard** - Portfolio health, metrics, trends
2. **Portfolio Views** - Filter by multiple dimensions
3. **Individual Reports** - Detailed initiative view
4. **Exports** - Excel/CSV, PDF, images

## Stage Gate Approval Process

1. Initiative owner requests stage transition
2. System notifies designated approvers
3. Approvers review initiative details
4. Approvers can:
   - ✅ Approve (initiative moves to next stage)
   - ❌ Reject (with mandatory feedback)
   - 💬 Request more information
5. System logs decision and notifies owner
6. Activity recorded in audit trail

## Notification Triggers

- Status changes
- Stage transition requests/approvals
- New comments and @mentions
- Assignment to initiative
- Approaching deadlines
- At risk or blocked status
- No update for 2 weeks (reminder to owner)
- Pending approval for 3 days (reminder to approver)

## Success Criteria (Year 1)

- 70%+ employee participation (submit ≥1 idea)
- 50%+ ideas progress beyond Ideation
- 30% reduction in average time to Sustained stage
- 100% initiative visibility (no shadow innovation)
- 80%+ user satisfaction score

## Implementation Phases

1. **Phase 1 (Months 1-3)**: MVP - Core board, CRUD, basic workflow
2. **Phase 2 (Months 4-5)**: Enhanced collaboration - Files, history, notifications
3. **Phase 3 (Months 6-7)**: Analytics - Dashboards, metrics, exports
4. **Phase 4 (Months 8-10)**: Advanced - Custom KPIs, automation, APIs
5. **Phase 5 (Months 11-12)**: Optimization - Performance, mobile, feedback

## Technical Requirements (NFRs)

- Page load: < 2 seconds
- Support: 1,000+ concurrent users
- Capacity: 10,000+ active initiatives
- Search: < 1 second results
- Uptime: 99.5% during business hours
- Browser: Latest 2 versions (Chrome, Firefox, Safari, Edge)
- Security: SSO/SAML, HTTPS, data encryption
- Accessibility: WCAG 2.1 Level AA

---

**For complete details, refer to [PROJECT_REQUIREMENTS.md](./PROJECT_REQUIREMENTS.md)**
