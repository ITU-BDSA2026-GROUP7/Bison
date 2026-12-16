---
title: "Bison Project Report"
subtitle: "Analysis, Design and Software Architecture, ITU, 2026"
author: "Group [no]"
numbersections: true
toc: true
header-includes:
  - \usepackage{float}
  - \floatplacement{figure}{H}
---

<!--
Comments like this one do not show up in the PDF.
Text in [square brackets] must be replaced.

Checklist before hand-in:
- [ ] Name, ITU ID and GitHub handle for every group member
- [ ] Short, precise sentences without fluff
- [ ] Spell- and grammar-checked
- [ ] All diagrams made in Visual Paradigm Community Edition
- [ ] All illustrations legible in the PDF
- [ ] Diagram sources and PDF exports in docs/diagrams
- [ ] Image files used in the report in docs/images
- [ ] Source code suitably documented in-code
- [ ] PDF named 2026_itubdsa_group_<no>_report.pdf and handed in on LearnIT
- [ ] Deployed system kept running until end of third week of January 2027

Build the PDF from the repository root:
  cd docs
  pandoc report.md -o 2026_itubdsa_group_<no>_report.pdf
-->

\newpage

# Group members {.unnumbered}

| Name     | ITU ID     | GitHub handle |
|----------|------------|---------------|
| [Name 1] | [ITU ID 1] | [handle 1]    |
| [Name 2] | [ITU ID 2] | [handle 2]    |
| [Name 3] | [ITU ID 3] | [handle 3]    |
| [Name 4] | [ITU ID 4] | [handle 4]    |
| [Name 5] | [ITU ID 5] | [handle 5]    |

# Design and architecture

## Domain model

<!-- Must be correct and complete. If you use ASP.NET Identity, show it. -->

![Domain model of Bison](images/domain_model.png){ width=100% }

[Short description of the entities and their relations.]

## Architecture — In the small

<!-- Show the layers of your onion architecture and which code is in which layer. -->

![Onion architecture of the code base](images/architecture_small.png){ width=100% }

[Short description of each layer and the direction of dependencies.]

## Architecture of deployed application

<!-- Show the server component and where it is deployed, a client component,
     and how the two communicate. -->

![Architecture of the deployed application](images/architecture_deployed.png){ width=100% }

[Short description of client, server, hosting and communication.]

## User activities

<!-- The illustrations must match the actual behaviour of the application. -->

### Non-authorized user

<!-- Start at the first page shown. Show everything this user can do. -->

![User journey before authentication](images/activity_unauthorized.png){ width=100% }

[Short description.]

### Authenticated user

<!-- Show what a user can do after authentication. -->

![User journey after authentication](images/activity_authorized.png){ width=100% }

[Short description.]

## Sequence of functionality/calls through Bison

<!-- UML sequence diagram. Start with an HTTP request from an unauthorized user
     to the root endpoint and end with the completely rendered page returned to
     the user. Include all kinds of calls and responses (HTTP, C# and others). -->

![Sequence of calls for a request to the root endpoint](images/sequence_root.png){ width=100% }

[Short description.]

## Own feature

<!-- The feature you chose in week 13. Focus on interactions with other features,
     and use it to show your development process and CI/CD scripts. -->

**Feature.** [Which feature you chose.]

**Implementation.** [How you implemented it.]

**Interaction with other features.** [What it affects and depends on.]

**Development process and CI/CD.** [Issue, branch, pull request, review, workflows.]

# Process

## Build, test, release, and deployment

<!-- UML activity diagram of the flow of activities in your GitHub Actions
     workflows. -->

![Build, test, release and deployment in GitHub Actions](images/activity_cicd.png){ width=100% }

[Briefly describe how the application is built, tested, released and deployed.]

## Team work

<!-- Take the screenshot right before hand-in. -->

![Project board right before hand-in](images/project_board.png){ width=100% }

**Unresolved tasks.** [Missing features or incomplete functionality.]

### From issue to merge

![Flow from new issue to merge into main](images/activity_issue_flow.png){ width=100% }

[Briefly describe how an issue is created, developed, reviewed and merged.]

## How to make *Bison* work locally

<!-- Examiners must know exactly what to do, in which order, and what they should
     see. Test these steps on a clean machine. Include any secrets or
     configuration needed, for example for authentication. -->

Prerequisites: [.NET SDK version and other tools.]

1. Clone the repository:

   ```bash
   git clone https://github.com/[organization]/[repository].git
   cd [repository]
   ```

2. Configure the application:

   ```bash
   [configuration commands, or remove this step]
   ```

3. Run the application:

   ```bash
   dotnet run --project [path/to/web/project]
   ```

4. Open [http://localhost:port] in a browser. You should see [expected result].

## How to run test suite locally

<!-- Assume the repository is already cloned. List every step, for example
     installing Playwright browsers or starting the application first. -->

```bash
[setup commands]
dotnet test
```

| Kind of test | What it tests | Location |
|--------------|---------------|----------|
| [Unit]       | [ ]           | [path]   |
| [Integration]| [ ]           | [path]   |
| [End-to-end] | [ ]           | [path]   |

# Ethics

## License

We chose the [license name] license for our software.

## LLMs, ChatGPT, CoPilot, and others

<!-- If you did not use any LLM, state that and delete the rest. -->

**LLMs used.** [Names of the tools and models.]

**When and how.** [What they were used for.]

**Validation.** [How you checked the generated code.]

**Helpfulness.** [To what degree the responses were helpful.]

**Effect on speed.** [Whether development became faster or slower.]

