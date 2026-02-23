# CLAUDE.md - AI Assistant Guide for AZ-104 Repository

**Last Updated:** 2026-01-24
**Repository:** AZ-104-MicrosoftAzureAdministrator
**Purpose:** Microsoft Azure Administrator Certification Training Materials

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [File Conventions](#file-conventions)
4. [Content Organization](#content-organization)
5. [Development Workflow](#development-workflow)
6. [AI Assistant Guidelines](#ai-assistant-guidelines)
7. [Common Tasks](#common-tasks)
8. [Critical Considerations](#critical-considerations)

---

## Repository Overview

### Purpose

This repository contains **official Microsoft Learning course materials** for the **AZ-104: Microsoft Azure Administrator** certification exam. It serves as:

- A central hub for hands-on lab instructions (14 labs total)
- Demonstration materials for Microsoft Certified Trainers (MCTs)
- Supporting infrastructure templates (ARM/Bicep) for Azure deployments
- A collaborative platform for MCTs to keep content current with Azure platform changes

### Target Audience

- **Microsoft Certified Trainers (MCTs)** teaching AZ-104 courses
- **Course authors** maintaining and updating lab content
- **Students** (indirectly, via instructor-provided materials)

### Key Characteristics

- **Live Content:** Frequently updated to reflect Azure platform changes
- **Collaborative:** MCTs contribute via pull requests
- **Automated Publishing:** CI/CD pipeline via Azure Pipelines builds and releases content
- **Jekyll-Based:** Uses GitHub Pages with MicrosoftLearning/Jekyll-Theme

---

## Codebase Structure

```
AZ-104-MicrosoftAzureAdministrator/
│
├── Instructions/                          # Primary training content
│   ├── Labs/                             # 14 hands-on lab instruction files
│   │   ├── LAB_01-Manage_Entra_ID_Identities.md
│   │   ├── LAB_02a_Manage_Subscriptions_and_RBAC_Entra.md
│   │   ├── LAB_02b-Manage_Governance_via_Azure_Policy.md
│   │   ├── LAB_03b-Manage_Azure_Resources_by_Using_ARM_Templates.md
│   │   ├── LAB_04-Implement_Virtual_Networking.md
│   │   ├── LAB_05-Implement_Intersite_Connectivity.md
│   │   ├── LAB_06-Implement_Network_Traffic_Management.md
│   │   ├── LAB_07-Manage_Azure_Storage.md
│   │   ├── LAB_08-Manage_Virtual_Machines.md
│   │   ├── LAB_09a-Implement_Web_Apps.md
│   │   ├── LAB_09b-Implement_Azure_Container_Instances.md
│   │   ├── LAB_09c-Implement-Azure-Container-Apps.md
│   │   ├── LAB_10-Implement_Data_Protection.md
│   │   └── LAB_11-Implement_Monitoring.md
│   │
│   ├── Demos/                            # 12 demonstration files for instructors
│   │   ├── 00 - readme.md               # Demo overview and guidelines
│   │   ├── 01 - Administer Identity.md
│   │   ├── 02 - Administer Governance and Compliance.md
│   │   ├── 03 - Administer Azure Resources.md
│   │   ├── 04 - Administer VIrtual Networking.md
│   │   ├── 05 - Administer Intersite Connectivity.md
│   │   ├── 06 - Administer Network Traffic Management.md
│   │   ├── 07 - Administer Azure Storage.md
│   │   ├── 08 - Administer Azure Virtual Machines.md
│   │   ├── 09 - Administer PaaS Compute Options.md
│   │   ├── 10 - Administer Data Protection.md
│   │   └── 11 - Administer Monitoring.md
│   │
│   └── media/                            # Visual assets (51 images)
│       └── az104-lab[XX]-*.png          # Architecture diagrams and screenshots
│
├── Allfiles/                             # Supporting resource files
│   └── Labs/                            # Infrastructure-as-Code templates
│       ├── 03/azuredeploydisk.bicep     # Bicep template for disk deployment
│       ├── 04/az104-04-*.json           # Lab 4 ARM templates
│       ├── 06/az104-06-vms-*.json       # Lab 6 VM templates
│       ├── 10/az104-10-vms-*.json       # Lab 10 VM templates
│       └── 11/az104-11-vm-template.json # Lab 11 VM template
│
├── .github/                              # GitHub governance and automation
│   ├── CONTRIBUTING.md                  # Contribution guidelines for MCTs
│   ├── PULL_REQUEST_TEMPLATE.md         # PR submission template
│   └── ISSUE_TEMPLATE.md                # Issue reporting template
│
├── _config.yml                           # Jekyll configuration for GitHub Pages
├── _build.yml                            # Azure Pipelines build configuration
├── readme.md                             # Repository overview and guidance
├── index.md                              # Content directory and lab index
├── LICENSE                               # Microsoft License
└── CLAUDE.md                             # This file - AI assistant guide

```

### Directory Purposes

| Directory | Purpose | File Count | Notes |
|-----------|---------|------------|-------|
| `Instructions/Labs/` | Hands-on lab instructions | 14 files | Core student/trainer content |
| `Instructions/Demos/` | Demonstration materials | 12 files | Instructor-facing content |
| `Instructions/media/` | Visual assets | 51 images | Architecture diagrams, screenshots |
| `Allfiles/Labs/` | ARM/Bicep templates | 9 files | Infrastructure deployment files |
| `.github/` | Repository governance | 3 files | Contribution/issue templates |

---

## File Conventions

### Naming Patterns

#### Lab Files
```
Pattern: LAB_[number]-[Topic_Description].md
Examples:
  - LAB_01-Manage_Entra_ID_Identities.md
  - LAB_02a_Manage_Subscriptions_and_RBAC_Entra.md
  - LAB_06-Implement_Network_Traffic_Management.md
```

#### Demo Files
```
Pattern: [number] - [Topic Description].md
Examples:
  - 01 - Administer Identity.md
  - 06 - Administer Network Traffic Management.md
```

#### ARM/Bicep Templates
```
Pattern: az104-[lab-number]-[resource-type]-[purpose].json
Examples:
  - az104-04-template.json
  - az104-06-vms-template.json
  - az104-10-vms-edge-parameters.json
```

#### Media Files
```
Pattern: az104-lab[number]-[description].png
Examples:
  - az104-lab01-architecture.png
  - az104-lab06-diagram.png
```

### File Types

| Extension | Purpose | Count | Usage |
|-----------|---------|-------|-------|
| `.md` | Markdown documentation | 27+ | Lab/demo instructions |
| `.json` | ARM templates/parameters | 8 | Infrastructure deployment |
| `.bicep` | Modern IaC templates | 1 | Disk deployment (Lab 03) |
| `.png` | Images/diagrams | 51 | Visual documentation |
| `.yml` | Configuration | 2 | Jekyll + Azure Pipelines |

### YAML Front Matter

All lab and demo files use YAML front matter for metadata:

**Lab Files:**
```yaml
---
lab:
    title: 'Lab [XX]: [Full Title]'
    module: '[Module Name]'
---
```

**Demo Files:**
```yaml
---
demo:
    title: 'Demonstration [XX]: [Full Title]'
    module: '[Module Name]'
---
```

### Content Structure (Lab Files)

Lab files follow a consistent structure:

```markdown
---
lab:
    title: 'Lab XX: Title'
    module: 'Module Name'
---

# Lab XX - Title

## Lab introduction
[Overview of the lab purpose and learning objectives]

## Estimated timing: XX minutes

## Lab scenario
[Real-world context for the lab exercises]

## Architecture diagram
![Diagram description](../media/az104-labXX-architecture.png)

## Job skills
+ Task 1: [Description]
+ Task 2: [Description]
[...]

## Task 1: [Title]
[Step-by-step instructions with Azure portal navigation]

1. Step 1
2. Step 2
[...]

### Subsection (if needed)

## Task 2: [Title]
[...]

## Review
[Summary questions and key takeaways]

## Cleanup
[Instructions to delete Azure resources to avoid charges]
```

---

## Content Organization

### 11 Training Modules

The course is organized into 11 modules, each covering specific Azure administration topics:

| Module | Topic | Labs | Demos |
|--------|-------|------|-------|
| 01 | Administer Identity | LAB_01 | Demo 01 |
| 02 | Administer Governance and Compliance | LAB_02a, LAB_02b | Demo 02 |
| 03 | Administer Azure Resources | LAB_03b | Demo 03 |
| 04 | Administer Virtual Networking | LAB_04 | Demo 04 |
| 05 | Administer Intersite Connectivity | LAB_05 | Demo 05 |
| 06 | Administer Network Traffic Management | LAB_06 | Demo 06 |
| 07 | Administer Azure Storage | LAB_07 | Demo 07 |
| 08 | Administer Azure Virtual Machines | LAB_08 | Demo 08 |
| 09 | Administer PaaS Compute Options | LAB_09a, LAB_09b, LAB_09c | Demo 09 |
| 10 | Administer Data Protection | LAB_10 | Demo 10 |
| 11 | Administer Monitoring | LAB_11 | Demo 11 |

### Lab Complexity

Labs range from 30-90 minutes and include:
- **Basic tasks:** User/group management, RBAC, policy
- **Intermediate tasks:** Virtual networking, storage, VMs
- **Advanced tasks:** Intersite connectivity, monitoring, backup/recovery

---

## Development Workflow

### Git Branch Strategy

- **Main Branch:** Not specified explicitly in git status
- **Feature Branches:** Follow pattern `claude/claude-md-[session-id]`
- **Current Working Branch:** `claude/claude-md-mksh2h8e920yieb8-3GiKc`

### Contribution Model

This repository follows the **Microsoft Learning MCT Contribution Model**:

1. **Pull Requests:** MCTs submit PRs for content updates
2. **Issue Tracking:** Bug reports and enhancement requests via GitHub Issues
3. **Collaborative Review:** Microsoft and course authors triage submissions
4. **Continuous Updates:** Content updated as Azure platform evolves

### CI/CD Pipeline

**Azure Pipelines** (`_build.yml`):
- Builds markdown content into distributable format
- Creates GitHub releases with versioned artifacts
- Publishes lab files as zip archives
- Runs on Ubuntu 16.04 with Microsoft Learning markdown-build container

### Jekyll Configuration

**GitHub Pages** (`_config.yml`):
- Theme: `MicrosoftLearning/Jekyll-Theme`
- Plugins: jekyll-sitemap, jekyll-mentions, jemoji
- Markdown processor: kramdown
- Hosted URL: `https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/`

---

## AI Assistant Guidelines

### Core Principles

When working with this repository as an AI assistant, follow these principles:

1. **Preserve Training Integrity**
   - Labs are designed for specific learning outcomes
   - Don't simplify or skip steps—they're pedagogically intentional
   - Maintain consistency with Azure portal UI (as of 2025/2026)

2. **Maintain Microsoft Style**
   - Use clear, instructional language
   - Follow existing tone and formatting
   - Include "Did you know?" boxes and notes where appropriate

3. **Keep Current with Azure**
   - Azure services evolve rapidly—verify current service names
   - Example: "Azure AD" → "Microsoft Entra ID" (name changed in 2023)
   - Update VM images to current versions (e.g., Windows Server 2025)

4. **Security First**
   - **CRITICAL:** Never commit passwords to JSON parameter files (removed April 2023)
   - Labs 4, 5, 6, 7, 10, 11 require users to provide passwords during deployment
   - Validate that templates don't expose credentials

5. **Cost Awareness**
   - Always include cleanup instructions
   - Remind users to delete resources after labs
   - Use cost-effective SKUs (Basic/Standard) where appropriate

### Content Modification Best Practices

#### When Updating Lab Instructions

✅ **DO:**
- Read the entire lab file before making changes
- Verify Azure portal paths and blade names are current
- Test ARM/Bicep templates if modified
- Update architecture diagrams if resource topology changes
- Maintain the existing task/step numbering structure
- Include estimated timing adjustments if steps change significantly
- Add notes for common pitfalls or clarifications
- Follow the existing markdown formatting style

❌ **DON'T:**
- Skip or combine tasks without pedagogical justification
- Introduce advanced concepts not covered in the module
- Change the learning objectives without broader context
- Remove troubleshooting notes or tips
- Alter the difficulty level arbitrarily
- Add vendor-specific tools or third-party dependencies

#### When Working with Templates

✅ **DO:**
- Validate JSON/Bicep syntax before committing
- Test template deployments in a sandbox subscription
- Update parameter files to remove default passwords
- Document required parameters clearly
- Use current Azure resource API versions
- Include comments for complex configurations

❌ **DON'T:**
- Hard-code credentials or secrets
- Use deprecated resource types or API versions
- Introduce dependencies on external/paid resources
- Modify templates without updating corresponding lab instructions

### Language and Tone Guidelines

#### Instructional Voice
```markdown
✅ Correct: "In the Azure portal, search for and select `Virtual Machines`."
❌ Incorrect: "You should probably look for VMs in the portal."

✅ Correct: "Select **Review + create** and then **Create**."
❌ Incorrect: "Click the create button to finish."
```

#### Notes and Tips
```markdown
✅ Correct:
>**Note:** This step may take 5-10 minutes to complete.

✅ Correct:
>**Did you know?** Dynamic groups update membership automatically based on user attributes.
```

#### Commands and UI Elements
- **Azure Portal UI Elements:** Use **bold** (e.g., **Create**, **Review + create**)
- **Code/Commands:** Use `backticks` (e.g., `az vm list`, `Microsoft Entra ID`)
- **Settings/Values:** Use `backticks` for consistency (e.g., `East US`, `Standard_B2s`)

### Common Update Scenarios

#### 1. Azure Service Rename
When Azure renames a service, update consistently:

```markdown
# Old
Search for and select `Azure Active Directory`.

# New
Search for and select `Microsoft Entra ID`.
```

#### 2. VM Image Update
Keep VM images current with latest stable releases:

```markdown
# Old
| Image | Windows Server 2019 Datacenter - Gen2 |

# New
| Image | Windows Server 2025 Datacenter - Gen2 |
```

#### 3. Portal Navigation Change
Azure portal frequently reorganizes blades:

```markdown
# Before Update: Verify current portal path
# Example: Settings > Backup might move to Data protection > Backup
```

#### 4. Deprecated Features
Remove or replace deprecated features:

```markdown
# Add note at top of task:
>**Note:** Classic resources are deprecated. This lab uses Azure Resource Manager (ARM) resources.
```

### Markdown Formatting Standards

#### Headers
```markdown
# Lab XX - Title (H1, only once at top)
## Task X: Task Title (H2, for major sections)
### Subsection (H3, for subsections within tasks)
```

#### Tables
```markdown
| Setting | Value |
| --- | --- |
| Name | `az104-vm1` |
| Region | **East US** |
```

#### Lists
```markdown
1. Numbered steps for sequential instructions
2. Each step starts with a capital letter
3. End with period if complete sentence

+ Task 1: Task description
+ Task 2: Task description (use + for task lists)

- Bullet points for non-sequential lists
- Another item
```

#### Links and References
```markdown
# Internal reference to media
![Diagram of lab architecture](../media/az104-lab01-architecture.png)

# External link
For more information, see [Azure documentation](https://docs.microsoft.com/azure).

# File reference
The template is located in `Allfiles/Labs/04/az104-04-template.json`.
```

---

## Common Tasks

### Task 1: Adding a New Lab

**Steps:**
1. Create new file: `Instructions/Labs/LAB_[XX]-[Topic].md`
2. Add YAML front matter with lab title and module
3. Structure content: Introduction → Scenario → Architecture → Tasks
4. Create architecture diagram: `Instructions/media/az104-lab[XX]-architecture.png`
5. Add supporting templates to `Allfiles/Labs/[XX]/` (if needed)
6. Update `index.md` with new lab entry
7. Test all steps in Azure portal
8. Commit with descriptive message: `Add LAB_XX: [Topic]`

### Task 2: Updating Lab for Azure Changes

**Steps:**
1. Read the full lab file to understand context
2. Identify what changed in Azure (service rename, UI change, new feature)
3. Update affected steps with current portal navigation
4. Add notes explaining changes (especially for instructors)
5. Verify dependent resources/templates still work
6. Test the updated lab end-to-end
7. Commit with message: `Update LAB_XX: [description of Azure change]`

### Task 3: Fixing a Template Issue

**Steps:**
1. Read the lab instructions that use the template
2. Review the template file in `Allfiles/Labs/[XX]/`
3. Identify the issue (syntax error, deprecated API, etc.)
4. Fix the template file
5. Validate JSON/Bicep syntax
6. Test deployment in a sandbox environment
7. Update lab instructions if parameter changes are needed
8. Commit with message: `Fix template issue in LAB_XX: [description]`

### Task 4: Creating a Demo

**Steps:**
1. Create new file: `Instructions/Demos/[XX] - [Module Topic].md`
2. Add YAML front matter with demo title and module
3. Structure content for instructor delivery (shorter than labs)
4. Focus on key concepts and visual demonstrations
5. Include speaking points or notes for instructors
6. Keep timing realistic (demos are typically 5-15 minutes)
7. Commit with message: `Add Demo [XX]: [Module Topic]`

### Task 5: Updating Documentation

**Steps:**
1. Identify which file needs updating:
   - `readme.md` for repository overview
   - `CONTRIBUTING.md` for contribution guidelines
   - `CLAUDE.md` (this file) for AI assistant guidance
2. Read the full file to understand context
3. Make targeted updates (don't rewrite unnecessarily)
4. Ensure consistency with Microsoft Learning style
5. Commit with message: `Update [filename]: [brief description]`

---

## Critical Considerations

### Security and Compliance

#### Password Policy (CRITICAL)
**Effective April 2023:** Admin passwords removed from JSON parameter files.

**Affected Labs:** 4, 5, 6, 7, 10, 11

**Implementation:**
- Parameter files must NOT contain default passwords
- Lab instructions must direct users to provide password during deployment
- Use Azure Key Vault references if appropriate for advanced scenarios

**Example Parameter File:**
```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "adminUsername": {
      "value": "Student"
    },
    "adminPassword": {
      "value": ""  // Must be empty - user provides during deployment
    }
  }
}
```

### Cost Management

**Azure Resource Cleanup:**
Every lab must include cleanup instructions at the end:

```markdown
## Cleanup

>**Note:** Remember to remove any newly created Azure resources that you no longer use. Removing unused resources ensures you will not see unexpected charges.

1. In the Azure portal, search for and select **Resource groups**.
2. Select the resource group created in this lab.
3. Select **Delete resource group**.
4. Type the resource group name to confirm.
5. Select **Delete**.
```

**Cost-Effective SKUs:**
- Use Basic/Standard tiers where possible
- Avoid Premium SKUs unless required for lab learning objectives
- Specify small VM sizes (B-series) for most labs
- Use short retention periods for backups/logs

### Testing and Validation

#### Before Committing Changes

**Checklist:**
- [ ] Markdown syntax is valid (no broken links or images)
- [ ] ARM/Bicep templates deploy successfully
- [ ] All Azure portal paths are current and accurate
- [ ] Estimated timing is realistic
- [ ] No credentials or secrets in code
- [ ] Architecture diagram matches current state
- [ ] Changes are backward-compatible (if applicable)
- [ ] Cleanup instructions are included/updated

#### Azure Environment Considerations

**Regional Availability:**
- Labs default to **East US** region
- Verify services are available in specified region
- Note regional constraints in lab introduction

**Subscription Requirements:**
- Most labs require standard Azure subscription
- Some features may not work in Azure for Students or free trials
- Document subscription limitations where applicable

**Service Dependencies:**
- Check for service prerequisites (e.g., Entra ID P2 for some features)
- Document any required service registrations
- Note provider registration requirements

### Accessibility and Inclusivity

**Language:**
- Use clear, inclusive language
- Avoid colloquialisms or region-specific idioms
- Provide text descriptions for all images

**Formatting:**
- Use semantic markdown (proper heading hierarchy)
- Ensure tables are screen-reader friendly
- Provide alternative text for images

**International Users:**
- Use UTC time references
- Include metric units alongside imperial (if applicable)
- Avoid culture-specific examples

### Version Control Best Practices

#### Commit Messages

Follow conventional commit style:

```bash
# Good commit messages
Update LAB_08: Migrate to Windows Server 2025 images
Fix template syntax error in az104-06-vms-template.json
Add note about regional service availability to LAB_04
Update CLAUDE.md: Add security policy section

# Bad commit messages
Update files
Fix bug
Changes
Updated lab
```

#### Branch Management

- Work on feature branches: `claude/claude-md-[session-id]`
- Never commit directly to main (if repository has branch protection)
- Keep branches focused on single logical changes
- Delete branches after merge

#### Pull Request Guidelines

Use the provided PR template (`.github/PULL_REQUEST_TEMPLATE.md`):

```markdown
**Module:**
[e.g., Module 08 - Administer Azure Virtual Machines]

**Lab/Demo:**
[e.g., LAB_08-Manage_Virtual_Machines.md]

**Description:**
[Brief description of changes]

**Related Issue:**
[Link to issue if applicable]
```

---

## Additional Resources

### External Documentation

- **Azure Documentation:** https://docs.microsoft.com/azure
- **AZ-104 Exam Guide:** https://docs.microsoft.com/learn/certifications/exams/az-104
- **MCT User Guide:** https://microsoftlearning.github.io/MCT-User-Guide/
- **Interactive Lab Simulations:** https://mslabs.cloudguides.com/guides/AZ-104%20Exam%20Guide%20-%20Microsoft%20Azure%20Administrator

### Microsoft Learning Repositories

This repository is part of the Microsoft Learning ecosystem. Related repositories:
- Other Azure certification courses (AZ-900, AZ-305, etc.)
- Microsoft 365 certification courses
- Power Platform certification courses

### GitHub Pages Hosting

- **Live Site:** https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/
- **Theme Repository:** https://github.com/MicrosoftLearning/Jekyll-Theme

---

## Change Log

| Date | Change | Updated By |
|------|--------|------------|
| 2026-01-24 | Initial CLAUDE.md creation | Claude AI Assistant |

---

## Questions or Issues?

For questions about this repository:
- **MCTs:** Use the MCT forums (not GitHub Issues)
- **Technical Issues:** Submit via `.github/ISSUE_TEMPLATE.md`
- **Course Content Feedback:** Use Microsoft Learn feedback links

---

**End of CLAUDE.md**
