# CLAUDE.md - AI Assistant Guide for AZ-104 Repository

## Repository Overview

**Repository:** AZ-104 Microsoft Azure Administrator
**Purpose:** Official Microsoft Learning course repository for instructor-led training (ILT)
**Primary Users:** Microsoft Certified Trainers (MCTs) and course authors
**Content Type:** Lab instructions, demonstration scripts, and supporting materials
**Publishing:** Jekyll-based GitHub Pages with automated build pipeline
**Active Maintenance:** Yes - regularly updated to reflect Azure platform changes

### Key Statistics
- **14 Lab Files** (~3,536 total lines, averaging ~250 lines per lab)
- **12 Demonstration Files** (instructor-focused)
- **51 Media Files** (architecture diagrams and screenshots)
- **7 Template Files** (Bicep and ARM JSON templates)

---

## Directory Structure

```
/AZ-104-MicrosoftAzureAdministrator/
├── Instructions/              # Main course content
│   ├── Labs/                  # Student lab exercises (LAB_##-*.md)
│   ├── Demos/                 # Instructor demonstration scripts
│   └── media/                 # Images and diagrams (PNG files)
├── Allfiles/                  # Lab support files
│   └── Labs/                  # Numbered subdirectories (03, 04, 06, 10, 11)
│       ├── ##/                # Contains JSON templates and parameters
│       └── 03/                # Contains Bicep templates
├── .github/                   # GitHub configuration
│   ├── CONTRIBUTING.md        # MCT contribution guidelines
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE.md
├── _config.yml                # Jekyll theme configuration
├── _build.yml                 # Azure DevOps build pipeline
├── index.md                   # Course homepage (auto-generates lab index)
├── readme.md                  # GitHub repository README
└── CLAUDE.md                  # This file - AI assistant guide
```

---

## File Naming Conventions

### Lab Files (`Instructions/Labs/`)
**Pattern:** `LAB_##-Descriptive_Title.md`

Examples:
- `LAB_01-Manage_Entra_ID_Identities.md`
- `LAB_04-Implement_Virtual_Networking.md`
- `LAB_08-Manage_Virtual_Machines.md`
- `LAB_09a-Implement_Web_Apps.md` (use a/b/c suffixes for related variants)

**Rules:**
- Two-digit lab number with leading zero
- Underscores for spaces in title
- Title case for main words
- Sequential numbering follows module order

### Demonstration Files (`Instructions/Demos/`)
**Pattern:** `## - Descriptive Title.md`

Examples:
- `00 - readme.md` (instructor instructions)
- `01 - Administer Identity.md`
- `07 - Administer Azure Storage.md`

**Rules:**
- Two-digit number with space separators
- Title case
- Demo numbers align with module numbers

### Support Files (`Allfiles/Labs/##/`)
**Bicep Templates:**
- `azuredeploydisk.bicep` (lowercase, descriptive)

**ARM Templates:**
- `az104-##-{resource-type}-template.json`
- `az104-##-{resource-type}-parameters.json`

Examples:
- `az104-04-vnet01-template.json`
- `az104-06-vm-template.json`

### Media Files (`Instructions/media/`)
**Pattern:** `az104-lab##-{element-name}.png`

Examples:
- `az104-lab01-architecture.png` (architecture diagrams)
- `az104-lab04-architecture.png`
- `az104-lab07-movetocool.png` (specific UI screenshots)

**Rules:**
- All lowercase
- Hyphens for separators
- PNG format only
- Descriptive element names

---

## Content Standards - Lab Files

### Required YAML Front Matter

```yaml
---
lab:
    title: 'Lab 01: Manage Microsoft Entra ID Identities'
    module: 'Administer Identity'
---
```

**Rules:**
- Must be at the top of every lab file
- Use `lab:` key (not `demo:`)
- Title format: `'Lab ##: Descriptive Title'`
- Module name must match one of 11 standard modules

### Standard Lab Structure

Every lab file MUST follow this exact order:

1. **YAML Front Matter** (required)
2. **Lab Title** (H1: `# Lab ## - Title`)
3. **Lab Introduction** - Overview paragraph
4. **Estimated Timing** - Format: `## Estimated timing: XX minutes`
5. **Lab Scenario** - Real-world business context
6. **Architecture Diagram** - Image reference: `![Description](../media/az104-lab##-architecture.png)`
7. **Job Skills** - Bulleted list with `+` prefix
8. **Task Sections** - Numbered tasks (H2: `## Task #: Description`)
9. **Clean Up Resources** - Resource deletion instructions
10. **Extend Your Learning with Copilot** (newer labs) - AI-assisted prompts
11. **Learn More with Self-paced Training** - Microsoft Learn links
12. **Key Takeaways** - Summary bullet points

### Job Skills Section Format

```markdown
## Job skills

+ Task 1: Create and configure user accounts.
+ Task 2: Create groups and add members.
```

**Rules:**
- Use `+` bullets (not `-` or `*`)
- One bullet per task
- Period at end of each line
- Aligns with task numbering below

### Task Section Format

```markdown
## Task 1: Create and configure user accounts

In this task, you will create and configure user accounts...

1. Sign in to the **Azure portal** - `https://portal.azure.com`.

1. Navigate to...

### Create a new user

1. In the **Manage** blade, select **Users**.

1. Create a new user with the following settings:

    | Setting | Value |
    | --- | --- |
    | User principal name | `az104-user1` |
    | Display name | `az104-user1` |
```

**Rules:**
- Tasks use H2 (`##`)
- Subtasks use H3 (`###`)
- All numbered steps use `1.` (auto-numbering)
- Nested sub-steps use 4-space indentation
- Configuration tables follow numbered steps with 4-space indent

---

## Content Standards - Demo Files

### Required YAML Front Matter

```yaml
---
demo:
    title: 'Demonstration 01: Administer Identity'
    module: 'Administer Identity'
---
```

**Rules:**
- Use `demo:` key (not `lab:`)
- Title format: `'Demonstration ##: Title'`
- Module name must match lab modules

### Demo Structure

Demos are more flexible than labs:
- Header/metadata (required)
- Reference links to documentation (common)
- Notes about prerequisites
- Numbered demonstrations (can have multiple per file)
- No cleanup, Copilot, or learning sections
- Instructor-paced, not rigid step-by-step

---

## Special Formatting Conventions

### Callout Boxes

**Information Notes:**
```markdown
>**Note:** Be sure to delete the default subnet before creating other subnets.
```

**Did You Know:**
```markdown
>**Did you know?** A tenant is a specific instance of Microsoft Entra ID.
```

**Warnings (rare):**
```markdown
>**Warning:** This action cannot be undone.
```

**Rules:**
- Use `>` for blockquote
- Bold the callout type with `**`
- Space after colon
- Single line preferred (no line breaks mid-sentence)

### Configuration Tables

```markdown
| Setting | Value |
| --- | --- |
| Resource group | `az104-rg4` (if necessary, create new) |
| Name | `CoreServicesVnet` |
| Region | **East US** |
```

**Rules:**
- Always 2 columns: Setting | Value
- Use `---` separator (exactly 3 hyphens)
- Backticks for literal values: `` `az104-rg4` ``
- Bold for UI emphasis: `**East US**`
- Parenthetical notes in Value column

### Code and UI References

**Inline Code:**
- URLs: `` `https://portal.azure.com` ``
- Resource names: `` `az104-user1` ``
- Commands: `` `Get-AzVM` ``

**Bold UI Elements:**
- Portal areas: `**Azure portal**`
- Blade names: `**Users**`, `**Overview**`
- Button names: `**Review + create**`

**Links:**
```markdown
[Link text](https://docs.microsoft.com/...)
```

### Image References

```markdown
![Diagram of the lab 01 architecture.](../media/az104-lab01-architecture.png)
```

**Rules:**
- Use relative paths from lab file location
- Descriptive alt text (for accessibility)
- Place after relevant section (usually after Architecture Diagram heading)

---

## Resource Naming Standards

### Resource Groups
**Pattern:** `az104-rg#` where # is the lab number

Examples:
- `az104-rg1` (Lab 01)
- `az104-rg4` (Lab 04)
- `az104-rg10` (Lab 10)

### Virtual Networks
**Pattern:** Descriptive names with organization context

Examples:
- `CoreServicesVnet`
- `ManufacturingVnet`

### Virtual Machines
**Pattern:** `az104-vm#` or descriptive names

Examples:
- `az104-vm0` (Lab 06)
- `az104-vm1` (Lab 06)

### Storage Accounts
**Pattern:** `az104` prefix + unique string (lowercase, no hyphens)

Example: `az104storage` + random suffix

**Rules:**
- Must be globally unique
- Lowercase only
- No hyphens or special characters
- 3-24 characters

### Regions
**Default:** `East US` (most common)

**Note:** Labs typically state "You may change the region, but the steps are written using **East US**"

---

## Development Workflows

### For AI Assistants Making Changes

1. **Read Before Editing**
   - ALWAYS read the entire lab file before making changes
   - Understand the lab flow and context
   - Verify current content matches your understanding

2. **Preserve Structure**
   - Maintain the exact 12-section lab structure
   - Don't reorder sections
   - Don't remove sections (even if empty)

3. **Follow Conventions**
   - Use exact formatting patterns shown above
   - Match existing tone and style
   - Keep resource naming consistent

4. **Update Related Files**
   - If changing lab content, check if media files need updates
   - If changing template references, verify Allfiles templates exist
   - If adding new labs, update index.md references

5. **Test Links and References**
   - Verify relative paths to media files
   - Check external documentation links
   - Ensure template file paths are correct

### Git Workflow

**For Changes to Lab Content:**

```bash
# Create feature branch (if not exists)
git checkout -b claude/descriptive-name

# Make changes to files
# (AI assistant edits files)

# Stage changes
git add Instructions/Labs/LAB_##-*.md

# Commit with clear message
git commit -m "Update LAB_##: Brief description of change"

# Push to origin
git push -u origin claude/descriptive-name
```

**Commit Message Guidelines:**
- Start with affected file type: `Update LAB_##:` or `Fix demo ##:`
- Be specific: `Update LAB_08: Change VM image to Windows Server 2025`
- Reference issues if applicable: `Fix LAB_04: Correct subnet configuration (#123)`

### Security Considerations (Important!)

**April 2023 Security Change:**
- Admin passwords REMOVED from JSON template parameter files
- Students must provide passwords during template deployment
- Affects Labs: 04, 05, 06, 07, 10, 11

**Rules:**
- NEVER commit hardcoded passwords
- NEVER commit sensitive credentials
- Use parameter placeholders in templates
- Document password requirements in lab instructions

---

## Module Structure

The repository covers 11 modules aligned with AZ-104 exam domains:

| Module # | Module Name | Lab(s) | Demo |
|----------|-------------|--------|------|
| 01 | Administer Identity | LAB_01 | 01 |
| 02 | Administer Governance and Compliance | LAB_02a, 02b | 02 |
| 03 | Administer Azure Resources | LAB_03b | 03 |
| 04 | Administer Virtual Networking | LAB_04 | 04 |
| 05 | Administer Intersite Connectivity | LAB_05 | 05 |
| 06 | Administer Network Traffic Management | LAB_06 | 06 |
| 07 | Administer Azure Storage | LAB_07 | 07 |
| 08 | Administer Azure Virtual Machines | LAB_08 | 08 |
| 09 | Administer PaaS Compute Options | LAB_09a, 09b, 09c | 09 |
| 10 | Administer Data Protection | LAB_10 | 10 |
| 11 | Administer Monitoring | LAB_11 | 11 |

---

## Jekyll and Publishing

### Jekyll Configuration (`_config.yml`)

The repository uses Jekyll to generate HTML pages from Markdown:

```yaml
remote_theme: MicrosoftLearning/Jekyll-Theme
markdown: kramdown
plugins:
  - jekyll-sitemap
  - jekyll-mentions
  - jemoji
```

### Auto-Generated Index (`index.md`)

The homepage uses Liquid templating to automatically generate lab and demo tables:

```liquid
{% assign labs = site.pages | where_exp:"page", "page.url contains '/Instructions/Labs'" %}
{% for activity in labs %}
| {{ activity.lab.module }} | [{{ activity.lab.title }}]({{ site.github.url }}{{ activity.url }}) |
{% endfor %}
```

**How It Works:**
1. Jekyll reads YAML front matter from all `.md` files
2. Filters pages by URL path (`/Instructions/Labs` or `/Instructions/Demos`)
3. Extracts `lab.module` and `lab.title` metadata
4. Generates table rows with links

**Implication for AI Assistants:**
- YAML front matter is critical - don't break it
- Title and module fields must be present and formatted correctly
- Index regenerates automatically on every build

### Build Pipeline (`_build.yml`)

Azure DevOps pipeline handles:
1. Configuration file copying
2. npm build process
3. GitHub release creation
4. Artifact publishing to Allfiles

**AI assistants don't need to modify this file** unless explicitly requested.

---

## Contribution Guidelines

### Who Can Contribute?

- **Microsoft Certified Trainers (MCTs)** - Primary contributors
- **Course Authors** - Official maintainers
- **Microsoft Learning** - Final approval authority

### What to Contribute?

**Encouraged:**
- Updates for Azure platform changes
- Corrections to outdated screenshots
- Fixes for broken instructions
- Clarifications for confusing steps
- New demonstrations for updated features

**Discouraged:**
- Changes to course pedagogy or scope
- Student handbook content (different repository)
- Formatting changes without functional improvement
- Opinion-based "improvements"

### How to Contribute?

1. **Fork the repository**
2. **Make changes** following conventions in this guide
3. **Test changes** (verify Markdown renders correctly)
4. **Submit Pull Request** using template in `.github/PULL_REQUEST_TEMPLATE.md`
5. **Respond to feedback** from course authors

**See:** `.github/CONTRIBUTING.md` for detailed MCT contribution guidelines

---

## Key Principles for AI Assistants

### 1. Preserve Learning Objectives

- Labs are pedagogically designed for specific learning outcomes
- Don't simplify steps that teach important concepts
- Don't add advanced features that distract from core skills
- Respect the progression from basic to advanced topics

### 2. Maintain Consistency

- Use exact same formatting patterns across all labs
- Keep resource naming conventions consistent
- Follow established tone and voice
- Don't introduce new conventions without discussion

### 3. Prioritize Accuracy

- Azure portal UI changes frequently - verify current accuracy
- Test resource names and configurations
- Check that links point to current Microsoft documentation
- Validate that templates in Allfiles match lab instructions

### 4. Respect the Audience

- Content is for MCT-led instruction, not self-paced learning
- Students may be Azure beginners - be explicit and clear
- Assume access to instructor for questions
- Avoid assumptions about prior knowledge

### 5. Think About Costs

- Labs use real Azure resources that cost money
- Include cleanup instructions at the end of every lab
- Use minimal resource sizes where possible
- Remind students to delete resources after completion

### 6. Accessibility Matters

- Use descriptive alt text for all images
- Structure content with proper heading hierarchy
- Use tables for tabular data (not lists)
- Ensure links have descriptive text (not "click here")

### 7. Security First

- Never commit credentials or passwords
- Follow the April 2023 security guidance
- Use secure practices in all examples
- Don't introduce security anti-patterns

---

## Common Tasks for AI Assistants

### Task: Update a Lab for Azure Portal Changes

1. Read the entire lab file
2. Identify specific UI elements that changed
3. Update step text to match new UI
4. Check if screenshots need updating (flag for MCT review)
5. Test the lab flow logically
6. Commit with clear description of what changed

### Task: Add a New Lab

1. Copy structure from existing lab in same module
2. Update YAML front matter with new lab number and title
3. Write all 12 standard sections
4. Create architecture diagram (or flag for creation)
5. Add corresponding entry in `Allfiles/Labs/##/` if templates needed
6. Verify `index.md` will auto-generate the new lab
7. Test all links and references

### Task: Fix a Bug in Lab Instructions

1. Read the lab section with the bug
2. Understand the intended behavior
3. Verify the fix doesn't break later steps
4. Update the specific step(s)
5. Check if the bug exists in related labs
6. Commit with reference to issue number if applicable

### Task: Update Resource Naming

1. Search for all occurrences of old name
2. Update in consistent pattern across file
3. Check configuration tables
4. Verify template references if applicable
5. Update screenshots if they show old names (or flag)

### Task: Modernize Azure Service References

1. Identify deprecated service names (e.g., "Azure AD" → "Microsoft Entra ID")
2. Search across all lab files for occurrences
3. Update consistently (don't miss any instances)
4. Preserve backwards context where helpful
5. Update related documentation links

---

## Anti-Patterns to Avoid

### Don't:
- ❌ Change YAML front matter format or keys
- ❌ Reorder the 12 standard lab sections
- ❌ Use different heading levels than standard
- ❌ Mix bullet point styles (`-` vs `*` vs `+`)
- ❌ Introduce new resource naming patterns
- ❌ Add emoji or casual language
- ❌ Remove cleanup instructions
- ❌ Hardcode credentials or passwords
- ❌ Change pedagogical sequence without consultation
- ❌ Add steps that aren't necessary for learning objective
- ❌ Reference Azure features not in course scope
- ❌ Make formatting changes that don't improve clarity

### Do:
- ✅ Follow exact formatting patterns from existing files
- ✅ Read entire context before making changes
- ✅ Preserve learning objectives and pedagogy
- ✅ Keep consistent tone and voice
- ✅ Update all related references when changing one thing
- ✅ Test logical flow of instructions
- ✅ Flag issues you can't fully resolve
- ✅ Write clear, specific commit messages
- ✅ Consider impact on students and instructors
- ✅ Verify links and references work

---

## Frequently Asked Questions

### Q: Can I add new sections to a lab file?

**A:** Only if absolutely necessary for correctness. The 12-section structure is standard. If you need to add content, incorporate it into an existing section. Discuss with course authors if you believe a new section is warranted.

### Q: Should I update screenshots when UI changes?

**A:** Flag the need for screenshot updates in your commit message or PR description. AI assistants typically cannot generate new screenshots. MCTs with Azure access can capture updated images.

### Q: What if a lab step no longer works due to Azure changes?

**A:** Update the step to match current Azure behavior. If it fundamentally breaks the learning objective, flag it as a critical issue for course author review. Include details about what changed and when.

### Q: Can I reorganize task order to be more logical?

**A:** No, unless there's a functional error (e.g., step 5 must happen before step 3). Task order is often pedagogically designed. Discuss with course authors if you believe reorganization is needed.

### Q: Should I add PowerShell/CLI alternatives to portal steps?

**A:** Not unless explicitly requested. These labs focus on portal-based administration. PowerShell/CLI content would be a scope change requiring course author approval.

### Q: What if I find a security vulnerability in lab instructions?

**A:** Immediately flag it as a critical security issue. Update the lab to follow secure practices. Reference the April 2023 security guidance as precedent. Security fixes take priority over other changes.

### Q: Can I improve the writing style or grammar?

**A:** Yes, but maintain the existing tone and voice. Corrections for clarity are welcome. Style changes for preference are not. Focus on accuracy and clarity over stylistic preference.

### Q: How do I handle region-specific Azure features?

**A:** Use East US as default (stated in labs). Note if features are region-specific. Provide alternatives if critical features aren't available in East US. Document regional limitations clearly.

---

## Version History

- **2026-01-24:** Initial CLAUDE.md creation - Comprehensive guide for AI assistants
- Repository actively maintained with frequent updates for Azure platform changes
- Major security update: April 2023 - Password removal from templates

---

## Additional Resources

- **GitHub Pages:** https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/
- **MCT User Guide:** https://microsoftlearning.github.io/MCT-User-Guide/
- **Interactive Lab Simulations:** https://mslabs.cloudguides.com/guides/AZ-104%20Exam%20Guide%20-%20Microsoft%20Azure%20Administrator
- **Course Feedback:** https://docs.microsoft.com/learn/certifications/courses/az-104t00

---

## Summary for AI Assistants

This repository is a professionally maintained Microsoft Learning course for Azure Administrator certification (AZ-104). When working with this codebase:

1. **Respect the structure** - 12-section lab format is mandatory
2. **Follow conventions** - Naming, formatting, and style are standardized
3. **Preserve pedagogy** - Learning objectives drive content decisions
4. **Prioritize accuracy** - Azure platform changes require frequent updates
5. **Think about users** - MCTs and students depend on clear, correct instructions
6. **Maintain consistency** - One change affects multiple places
7. **Security matters** - Never commit credentials
8. **Test logically** - Verify instruction flow makes sense
9. **Document changes** - Clear commit messages help reviewers
10. **Ask when uncertain** - Flag issues for human review

This guide should be referenced for all work in this repository. When in doubt, follow existing patterns from similar files.
