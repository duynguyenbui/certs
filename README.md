# Cloud Certifications Vault (AWS & Azure)

An Obsidian vault and Git repository for learning **AWS** and **Azure** certifications — separating structured **courses**, **certification exam prep**, **evergreen service notes**, **isolated hands-on labs**, and **cross-cloud comparisons**.

## Repository Structure

```text
certs/
├── 00-Home.md                # Obsidian Vault Dashboard / Master MOC
├── _assets/                  # Images, screenshots, architecture diagrams
├── _templates/               # Obsidian note templates
├── courses/                  # Course-by-course lecture notes (learning inputs)
│   ├── aws/
│   ├── azure/
│   └── general/              # Cloud-agnostic courses (e.g., Terraform, Networking)
├── certs/                    # Exam-focused prep (blueprints, mock tests, cheatsheets)
│   ├── aws/
│   └── azure/
├── services/                 # Evergreen, single-source-of-truth cloud service notes
│   ├── aws/
│   └── azure/
├── labs/                     # Isolated hands-on labs (1 folder = 1 self-contained lab)
│   ├── aws/
│   └── azure/
└── cross-cloud/              # AWS ↔ Azure service mappings & shared fundamentals
```

## Workflow & Conventions

1. **Taking a course** → Create `courses/<provider>/<course-slug>/_index.md` using `_templates/course-overview.md` and keep lecture notes in `notes/`.
2. **Distilling core services** → Keep reusable service notes in `services/<provider>/<category>/<service>.md` using `_templates/service-note.md` so multiple exams can `[[link]]` to the same note.
3. **Prepping for a certification** → Create `certs/<provider>/<exam-code>/` with `_index.md` (from `_templates/cert-overview.md`), `domains/`, `practice-exams/`, and `cheatsheet.md`. Log missed practice questions with `_templates/practice-mistake.md`.
4. **Running a hands-on lab** → Create an isolated folder `labs/<provider>/lab-XX-<topic>/` containing a `README.md` (from `_templates/lab-readme.md`) alongside its standalone code/IaC files (Terraform, Bicep, CloudFormation, CLI scripts, Python, etc.). Always complete the **Teardown / Cleanup** checklist to avoid unexpected cloud charges.

## Obsidian Setup (Cross-Machine Sync)

Shared Obsidian settings are tracked in `.obsidian/` (while ephemeral session state like `workspace.json` is gitignored):

- **Attachments folder**: `_assets`
- **Templates folder**: `_templates`
- **Link format**: Shortest path when possible (`[[wikilinks]]`)
- **Excluded code/build folders**: `.terraform/`, `.venv/`, `node_modules/`, `__pycache__/`, `.aws-sam/`, `cdk.out/`

To use on a new machine, clone this repository and open the folder as an existing vault in Obsidian.
