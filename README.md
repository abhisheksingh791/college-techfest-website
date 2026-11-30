::: {align="center"}
# College Technical Fest

### Management Website

**A collaborative student project to plan, build, and manage a college
technical fest website.**

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Project-Academic%20%7C%20Learning-2563eb?style=for-the-badge" alt="Academic project">`{=html}
`<img src="https://img.shields.io/badge/Version-1.0-7c3aed?style=for-the-badge" alt="Version 1.0">`{=html}
`<img src="https://img.shields.io/badge/Status-In%20Development-f59e0b?style=for-the-badge" alt="In development">`{=html}
```{=html}
</p>
```
*Built collaboratively with GitHub for code management and Asana for
project planning.*
:::

------------------------------------------------------------------------

## Overview

The **College Technical Fest Management Website** is an academic team
project designed to give students a simple online platform to explore
technical-fest events and register for activities. A basic
administrative view is also planned for demonstrating registration
management.

Alongside website development, the team will practise a professional
collaborative workflow:

-   **GitHub** --- source code, version history, Issues, labels,
    milestones and Pull Requests.
-   **Asana** --- task planning, team responsibilities, deadlines,
    dependencies and progress monitoring.

> **Learning focus:** Collaborative Project Planning and Monitoring
> using GitHub and Asana.

## Project at a Glance

  ------------------------ -------------------------------
  **Project type**         Academic / Learning Project
  **Domain**               College Event Management
  **Repository**           `college-techfest-website`
  **Development status**   In Development
  **Version control**      Git + GitHub
  **Project planning**     Asana
  **Institution**          Add college / university name
  **Academic session**     Add academic session
  ------------------------ -------------------------------

## Planned Features

```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<td width="50%">
```
### Home Page

A landing page with fest name, dates, announcements and navigation.

```{=html}
</td>
```
```{=html}
<td width="50%">
```
### Event Listing

A collection of technical events with names, dates and descriptions.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td width="50%">
```
### Student Registration

A form to collect student details and selected event.

```{=html}
</td>
```
```{=html}
<td width="50%">
```
### Login Page

A basic login interface for the project demonstration.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td width="50%">
```
### Admin View

A simple view to display sample registration information.

```{=html}
</td>
```
```{=html}
<td width="50%">
```
### Responsive Layout

Pages planned to work on desktop and mobile screens.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
### Feature progress

  Feature                     Status
  --------------------------- -----------
  Home page                   `Planned`
  Event listing               `Planned`
  Student registration        `Planned`
  Login page                  `Planned`
  Admin view                  `Planned`
  Testing and documentation   `Planned`

Update these statuses as the team completes each feature.

## Technology & Tools

  Area                 Technology
  -------------------- ---------------------------
  Frontend             HTML, CSS, JavaScript
  Backend              To be decided by the team
  Database             To be decided by the team
  Version control      Git
  Code collaboration   GitHub
  Project planning     Asana

> The backend and database have not yet been finalised. Update this
> section when the team makes its technology decisions.

## How the Team Workflow Works

``` mermaid
flowchart TD
    A["Plan requirements in Asana"] --> B["Create GitHub Issues"]
    B --> C["Assign owner and deadline"]
    C --> D["Create a feature branch"]
    D --> E["Develop and test the feature"]
    E --> F["Commit and push changes"]
    F --> G["Open a Pull Request"]
    G --> H{"Review approved?"}
    H -- "Changes required" --> E
    H -- "Approved" --> I["Merge into main"]
    I --> J["Update Asana task"]
    J --> K["Monitor progress and deliver"]
```

## Getting Started

### 1. Prerequisites

Install the following tools before starting:

  ---------------------------------------------------------------------------------------
  Tool                    Purpose                 Link
  ----------------------- ----------------------- ---------------------------------------
  Git                     Version control on your [Download
                          computer                Git](https://git-scm.com/downloads)

  Visual Studio Code      Code editor             [Download VS
                          (recommended)           Code](https://code.visualstudio.com/)

  GitHub account          Host and collaborate on [Create
                          code                    account](https://github.com/signup)

  Asana account           Plan and track project  [Open Asana](https://asana.com/)
                          work                    
  ---------------------------------------------------------------------------------------

### 2. Clone this repository

Open PowerShell, Command Prompt, or the VS Code terminal and run:

``` bash
git clone https://github.com/USERNAME/college-techfest-website.git
```

Replace `USERNAME` with the GitHub account or organisation that owns
this repository.

### 3. Open the project folder

``` bash
cd college-techfest-website
code .
```

If the `code` command is not available, open Visual Studio Code and
select **File → Open Folder**.

### 4. Run the current project

When the team adds `index.html`, open it in a browser. If you use the VS
Code Live Server extension:

1.  Open the project folder in VS Code.
2.  Open `index.html`.
3.  Right-click inside the file.
4.  Select **Open with Live Server**.

Additional setup instructions should be added here if a backend or
database is introduced.

## Suggested Repository Structure

``` text
college-techfest-website/
│
├── README.md
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
└── docs/
    └── project-notes.md
```

*This is a suggested starting structure. The team can update it as the
project grows.*

## Git Workflow

Use a separate branch for each feature. Avoid making routine feature
changes directly on `main`.

### Step 1 --- Get the latest code

``` bash
git switch main
git pull origin main
```

### Step 2 --- Create a feature branch

``` bash
git switch -c feature/homepage
```

Suggested branch names:

``` bash
git switch -c feature/event-listing
git switch -c feature/registration-form
git switch -c feature/login-page
```

### Step 3 --- Make changes and check status

Edit your files, save them, then run:

``` bash
git status
```

### Step 4 --- Stage and commit

``` bash
git add .
git commit -m "Add homepage layout"
```

Use a short, meaningful commit message describing your changes.

### Step 5 --- Push your branch

``` bash
git push -u origin feature/homepage
```

Use your actual branch name if it is different.

### Step 6 --- Create a Pull Request

1.  Open the repository on GitHub.
2.  Select **Compare & pull request**, or go to **Pull requests → New
    pull request**.
3.  Set the base branch to `main` and compare it with your feature
    branch.
4.  Describe what you changed and how you tested it.
5.  Create the Pull Request.
6.  Ask a teammate to review your code.
7.  Merge after approval and required checks.

### Step 7 --- Update local `main`

``` bash
git switch main
git pull origin main
```

## GitHub Project Management

Use GitHub Issues to record features, tasks and bugs.

### Suggested Issues

-   [ ] Create the home page.
-   [ ] Build the event listing page.
-   [ ] Create the student registration form.
-   [ ] Design the login page.
-   [ ] Create the admin view.
-   [ ] Test navigation and form validation.
-   [ ] Prepare project documentation.

### Suggested Labels

  Label             Use
  ----------------- ------------------------------------------
  `frontend`        User interface and browser-side work
  `backend`         Server-side work
  `bug`             Something that does not work as expected
  `documentation`   README and project documents
  `testing`         Test cases and quality checks
  `priority-high`   Work needing urgent attention

### Suggested Milestones

  Milestone                Expected outcome
  ------------------------ --------------------------------------------
  UI Design Complete       Main page layouts are ready
  Core Features Complete   Planned pages and features are implemented
  Testing Complete         Key features have been tested
  Final Submission         Documentation and demonstration are ready

## Asana Project Planning

Create an Asana project named **College Tech Fest Website**.

### Suggested workflow sections

`To Do` → `In Progress` → `Review / Testing` → `Completed`

### Suggested tasks

  -----------------------------------------------------------------------
  Task                                Example subtasks
  ----------------------------------- -----------------------------------
  Design the home page                Plan layout · Create header · Add
                                      fest information

  Build event listing                 Create event cards · Add event
                                      details · Check mobile layout

  Build registration form             Add fields · Validate required
                                      fields · Show confirmation

  Prepare testing                     Test navigation · Test form
                                      validation · Record bugs

  Prepare final report                Add screenshots · Explain tools ·
                                      Write conclusion
  -----------------------------------------------------------------------

Assign each task to one responsible team member and set a realistic due
date. Add dependencies only when one task genuinely needs another task
to finish first.

## Team Members & Responsibilities

Replace the sample entries below with your actual team details.

  Team member   Responsibility             GitHub username
  ------------- -------------------------- -----------------
  Member 1      Team Leader / Reviewer     `@username`
  Member 2      Frontend Developer         `@username`
  Member 3      Backend / Data Developer   `@username`
  Member 4      Tester / Documenter        `@username`

## Testing Checklist

Use this checklist during testing and before the final demonstration.

-   [ ] Home page opens correctly.
-   [ ] Navigation links work.
-   [ ] Event information is displayed correctly.
-   [ ] Registration form validates required fields.
-   [ ] Login interface displays correctly.
-   [ ] Admin view displays the intended demonstration data.
-   [ ] Pages are checked on desktop and mobile screen sizes.
-   [ ] Changes are reviewed before merging into `main`.

## Project Links

Add the actual links when they are available.

  Resource                Link
  ----------------------- ------------------------------
  GitHub repository       `Add repository URL`
  Asana project           `Add Asana project URL`
  Project demonstration   `Add demo URL, if available`

## Contribution Guidelines

We welcome contributions from all assigned team members.

1.  Create a separate feature branch for your work.
2.  Keep commits focused and use clear commit messages.
3.  Test your changes before creating a Pull Request.
4.  Explain your changes in the Pull Request description.
5.  Review teammates' Pull Requests respectfully.
6.  Update the related GitHub Issue and Asana task.
7.  Never commit passwords, API keys, access tokens or private student
    information.

## Academic Use

This repository is maintained for educational use as part of the
practical exercise:

**Collaborative Project Planning and Monitoring using GitHub and Asana**

Students should be able to demonstrate repository creation, issue
tracking, labels, milestones, branches, commits, Pull Requests, task
assignment, deadlines, dependencies and progress monitoring.

------------------------------------------------------------------------

::: {align="center"}
**Made for learning. Built through collaboration.**

*Maintained by the Student Project Team*

**Institution:** Add college / university name\
**Academic Session:** Add academic session
:::
