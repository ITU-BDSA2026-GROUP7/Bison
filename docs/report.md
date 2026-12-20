---
title: "Bison Project Report"
subtitle: "Analysis, Design and Software Architecture, ITU, 2026"
author: "Group 7"
date: "December 2026"
numbersections: true
toc: true
geometry: margin=2cm
papersize: a4
header-includes:
- \usepackage{float}
- \floatplacement{figure}{H}
- \setlength{\emergencystretch}{6em}
- \usepackage{pdflscape}
- \newcommand{\blandscape}{\begin{landscape}}
- \newcommand{\elandscape}{\end{landscape}}
---

<!--
Comments like this one do not show up in the PDF.

Build the PDF from the repository root:
cd docs
pandoc report.md -o 2026_itubdsa_group_7_report.pdf
-->

\newpage

# Group members {.unnumbered}

| Name                | ITU ID | GitHub handle |
|---------------------|--------|---------------|
| Abdallah Alhamedi   | aalh   | Abiated       |
| Eskild Kristiansen  | eskk   | Eskild1258    |
| Frederik Nordentoft | fnor   | FranmanV2     |
| Markus Wu           | mwuu   | Tagrende      |
| Storm Tang Holbek   | stoh   | BareStorm     |

# Design and architecture

## Domain model

An `Author` is our user. It inherits from ASP.NET Core Identity's `IdentityUser<int>`, which gives it an id, a user name, an email and a password hash. `Author` only adds a display name.

An `Author` creates `Post`s and casts `Vote`s. `Post` is abstract and has three kinds: `Observation`, `Comment` and `Proposal`. `Post` and `Vote` both inherit from `AuthoredEntity`, so each of them has an id and a time stamp. A `Post` has a text and counts its up- and downvotes. A `Vote` belongs to one `Post` and has a direction: `true` is an upvote and `false` is a downvote.

`Comment`s and `Proposal`s are always made on one `Observation`, and they cannot exist without it. An `Observation` can identify the observed creature with a `Taxon`, or leave it open ("Don't know"). A `Proposal` always suggests a `Taxon`. Many observations and proposals can point to the same taxon. Taxa form a hierarchy: a `Taxon` has at most one parent and any number of children.

An `Observation` can have a picture. A picture must be licensed under one of the Creative Commons licenses in `CreativeCommonsLicense`.

\blandscape

![Domain model of Bison](images/domain_model.png){ width=25cm }

\elandscape

## Architecture — In the small

![Onion architecture of the code base](images/architecture_small.png){ width=17cm }

The code follows an onion architecture with four layers. Dependencies only point inwards.

1. **Domain core** (`Bison.Core`). The entities in `Bison.Core.Domain`, the data transfer objects in `Bison.Core.DTO`, and the taxon filter, which is specified and verified in Dafny and compiled to C#. This layer does not depend on any other layer.
2. **Repositories and persistence.** The repositories in the namespace `Bison.Infrastructure.Repositories` read and write data through Entity Framework Core. The class `BisonDBContext` in the namespace `Bison.Infrastructure.Persistence` maps the domain entities to the SQLite database. The repositories return DTOs, not entities.
3. **Services** (`Bison.Infrastructure.Services`). The application logic, for example paging, voting rules, and collecting or deleting a user's data. Services only talk to repositories.
4. **UI, startup and tests**. The web application `Bison.Razor` with its Razor pages, the seeding of the database in `Bison.Infrastructure.Data`, and the test projects `Bison.Razor.Tests` and `Bison.Razor.E2E.Tests`.

The page models in `Bison.Razor` only call services. They never use a repository or the database directly.

## Architecture of deployed application

Bison is a server-side rendered web application. The client is a web browser. The server is the ASP.NET Core 8 application `Bison.Razor`. It runs on Azure App Service under the name `bdsagroup7bison` at <https://bdsagroup7bison.azurewebsites.net>. The App Service runs on Linux in the region France Central, on the Free F1 plan.

**Communication.** The browser sends HTTPS requests. The server answers with HTML pages rendered by Razor Pages. Forms (new observation, comment, proposal, vote, forget me) are sent as POST requests. Razor Pages adds and checks an anti-forgery token on each form. After login, the browser sends an authentication cookie with every request. The App Service setting "HTTPS Only" is on, so Azure redirects HTTP to HTTPS before a request reaches the application. The application also redirects HTTP to HTTPS itself, and outside development it sends an HSTS header.

**Data.** The server stores all data in a SQLite database through Entity Framework Core. The path of the database file comes from the environment variable `BISON_EF_DBPATH`. If the variable is not set, the file `bison-ef.db` is placed in the temporary folder. The database is created and seeded when the application starts. Uploaded pictures are stored as files in `wwwroot/uploads/observations`. The database only stores the path of each picture.

**External services.** GitHub is the second way to log in, through OAuth. The browser is sent to GitHub to log in and returns to the callback `/signin-github`. Bison has two GitHub OAuth applications: one for local development and one for the deployed application. The client id and client secret of the deployed application are stored as application settings in Azure App Service. They are not in the repository.

\blandscape

![Architecture of the deployed application](images/architecture_deployed.png){ width=25cm }

\elandscape

## User activities

### Non-authorized user

![User journey before authentication](images/activity_unauthorized.png){ width=17cm }

A non-authorized user starts at the root endpoint `/`. There is no page at `/`, so the server redirects to `/obs`. This page shows the public timeline with all observations, newest first. The timeline is split into pages, and the user can filter it by taxon. From the timeline, the user can open one observation at `/ob/{id}` and read its comments and proposals, or open the timeline of one author at `/obs/{author}`.

The navigation bar shows "Public Observations", "Register" and "Login". The user can register with an email and a password. The user can log in with an email and a password, or with GitHub. If registration or login fails, the page shows an error message and the user can try again.

A non-authorized user can only read. The forms for observations, comments, proposals and votes are not shown. If the user sends such a request anyway, or opens `/aboutme` directly, the server redirects them to the login page.

### Authenticated user

![User journey after authentication](images/activity_authorized.png){ width=17cm }

After login, the user is sent back to the public timeline. The navigation bar now shows "My Observations", "Public Observations", "about me" and "Logout".

On the public timeline, the user can share an observation. The user writes what they saw and picks a taxon from a list, or "Don't know". The user can also upload a picture, which must have a Creative Commons license. On an observation page, the user can write a comment, or make a proposal that suggests a taxon and explains why. The user can upvote or downvote observations, comments and proposals. If an input is not valid, the page shows an error message and nothing is saved.

"My Observations" shows the user's own timeline. "about me" shows all data Bison stores about the user: personal data, external logins, observations, comments, proposals and votes. From there, the user can press "Forget me!". On the next page the user chooses whether to keep or delete their observations. Kept observations stay online, but now show "deleted user" as author. After confirming, the account is deleted and the user is logged out. "Logout" ends the session and sends the user back to the public timeline.

## Sequence of functionality/calls through Bison

The sequence starts when a non-authorized user opens Bison in a browser. The browser sends `GET /` over HTTPS.

The request goes through the ASP.NET Core middleware pipeline: HTTPS redirection, static files, routing, authentication and authorization. The request has no authentication cookie, so the user is anonymous. There is no page at `/`. `Program.cs` maps `/` to a redirect, so the server answers `302 Found` with the location `/obs`.

The browser then sends `GET /obs`. Routing selects the Razor page `Public`, and ASP.NET Core creates a `PublicModel`. Dependency injection gives the page model its services. The services get their repositories, and the repositories share one `BisonDBContext` for the request.

The method `PublicModel.OnGet` calls `LoadTimeline`. To fill the filter list, `LoadTimeline` first calls `TaxonService.GetTaxa`, which gets the taxa from `TaxonRepository.GetTaxa`. Then it asks for the first page of observations with `ObservationService.GetObservations(1)`. A page holds 32 observations, so the service asks for one extra row with `PostRepository.GetObservations(0, 33)`. If 33 rows come back, there is a next page.

The repositories build LINQ queries on `BisonDBContext`. EF Core translates each query to SQL and sends it to the SQLite database. SQLite returns the rows, and EF Core maps them to DTOs. The services turn the DTOs into view models, and `ObservationService` returns an `ObservationPage` to the page model.

The page model returns a page result. Razor renders `Public.cshtml` inside `_Layout.cshtml`. Because the user is anonymous, the layout shows the links "Public Observations", "Register" and "Login", and no form for new observations. The server answers `200 OK` with the complete HTML page. Finally, the browser requests the CSS file, the icon and the images, which the server sends from `wwwroot`.

\blandscape

![Sequence of calls for a request to the root endpoint](images/sequence_root.png){ width=25cm }

\elandscape

## Own feature

**Feature.** For our own feature, we chose votes: users can upvote posts they like and downvote posts they dislike. A post is an observation, a comment or a proposal.

**Implementation.** We added the entity `Vote`. Like a post, it inherits from `AuthoredEntity`, so it has an author and a time stamp. A `Vote` also stores the id of the post it is on, and a boolean `Direction`: `true` is an upvote and `false` is a downvote. Every vote is stored in the database. We added the counters `UpVotes` and `DownVotes` to `Post`. They change when a vote is cast or removed, and the UI shows them next to each post. `VoteRepository` stores, removes and looks up votes, and refuses to store a second vote by the same user on the same post. `VoteService` passes the calls on from the page models. The page models decide what a click on a vote button means, which gives these rules:

- A user can vote at most once on the same post.
- Voting again in the same direction removes the earlier vote.
- A user cannot vote in the opposite direction while their earlier vote exists. The page then shows an error message.

**Interaction with other features.** Votes depend on Bison's core features: there are no votes without authors and posts. Because a vote belongs to an author, it is personal data. We therefore added a user's votes to the "about me" page. Voting itself is only possible for logged-in users, so it also depends on authentication. When a user uses "Forget me!", their votes are deleted together with their account. The vote counters on the posts are not changed, so they still count the deleted votes, but no longer show who cast them.

**Development process and CI/CD.** The feature was implemented on the branch `feature/votes` and merged through pull request #126. The build and test workflow ran on the pull request, and all checks passed. Another group member reviewed the code together with the author in person, and the author then merged pull request #126 into `main`. The merge started the deployment workflow, which ran the tests again and deployed the new version to Azure. We created issue #127 for the feature only after the merge, so that it is also tracked on our project board.

# Process

## Build, test, release, and deployment

![Build, test, release and deployment in GitHub Actions](images/activity_cicd.png){ width=17cm }

Bison uses GitHub Actions. Two workflows build and test the code, and one of them also deploys it. Two smaller workflows label new issues (`project-mgmt.yml`) and build a preview PDF of this report (`report-pdf.yml`).

**Build and test (`build_and_test.yml`).** It runs on every push to `main` and on every pull request to `main`. It does the following:

1. Check out the repository and install .NET 8.
2. Restore the dependencies, the Dafny tool and the Z3 solver.
3. Verify the Dafny specification of the taxon filter.
4. Build the solution.
5. Install the Chromium browser for Playwright.
6. Run all tests: unit tests, integration tests and end-to-end tests.

A failing step marks the pull request as failed. The workflow uses dummy GitHub OAuth values, so the application can start in CI without real secrets.

**Deployment (`main_bdsagroup7bison.yml`).** It runs on every push to `main` and can also be started by hand. It has two jobs:

1. `build`: build `Bison.Razor` in release mode, run the tests in `Bison.Razor.Tests`, publish the application, and upload it as an artifact.
2. `deploy`: starts only if the build job succeeded and the branch is `main`. It downloads the artifact, logs in to Azure, and deploys to the production slot of the App Service `bdsagroup7bison`.

Because deploy depends on build, a failing test stops the deployment. The end-to-end tests are not part of this workflow. They run in the build and test workflow on the pull request, before the merge.

**Authentication to Azure.** The workflow logs in with OpenID Connect through the `azure/login` action. It uses a federated credential, so GitHub gets a short-lived token. No Azure password or client secret is stored in GitHub. The identity has the role *Website Contributor* on the App Service.

**Release.** Bison has two git tags, `v-test` and `v1.0.0-test`. Both point to the same commit from the early command-line phase of the project. The web application has no separate release step: every change that is merged to `main` and passes the tests is released by deploying it to Azure.

## Team work

![Project board right before hand-in](images/project_board.png){ width=17cm }

**Unresolved tasks.** All planned features are implemented, but two tasks about votes are still open on our project board:

- **Switching a vote (#128).** Users can upvote and downvote observations, comments and proposals, but they cannot switch directly from one to the other. If they try, the application shows an error message. They must first remove their vote by clicking the same button again, and then vote the other way.
- **UI and end-to-end tests for voting (#129).** Our unit tests cover casting a vote and rejecting duplicate or opposite votes. Removing a vote is not tested, and no UI or end-to-end test covers voting. Errors in the vote buttons or counters could therefore go unnoticed.

### From issue to merge

![Flow from new issue to merge into main](images/activity_issue_flow.png){ height=22cm }

Our issues are based on the weekly project assignments. The tasks of a week are divided between the group members, and each member creates an issue for their part. The title is a user story, and the description lists the acceptance criteria. When an issue is opened, the workflow `project-mgmt.yml` labels it `enhancement`.

The developer works on a separate branch and opens a pull request to `main`. The build and test workflow runs on the pull request. If a check fails, the developer fixes the problem and updates the pull request. When all checks pass, another group member reviews the work against the acceptance criteria. We did the reviews in person, together with the developer, and not through GitHub's review feature. Therefore our pull requests show no reviews on GitHub. If a criterion is not fulfilled, the developer fixes it and the loop starts again. If all criteria are fulfilled, the author or the reviewer merges the pull request into `main`.

## How to make *Bison* work locally

Prerequisites: the .NET 8 SDK and Git. PowerShell (`pwsh`) is only needed for the end-to-end tests.

1. Clone the repository:

    ```bash
    git clone https://github.com/ITU-BDSA2026-GROUP7/Bison.git
    cd Bison
    ```

2. Configure GitHub login. Bison reads a GitHub OAuth client id and client secret at startup, and it does not start without them. They are not in the repository. Store them as user secrets:

    ```bash
    cd src/Bison.Razor
    dotnet user-secrets set "authentication:github:clientId" "<client id>"
    dotnet user-secrets set "authentication:github:clientSecret" "<client secret>"
    ```

    Any values let the application start. To log in with GitHub, use the client id and secret of a GitHub OAuth app with the callback URL `http://localhost:5273/signin-github`.

3. Run the application from the folder `src/Bison.Razor`:

    ```bash
    dotnet run
    ```

    The first start takes a little longer, because the SQLite database is created and filled with seed data. By default the database file `bison-ef.db` is placed in the temporary folder. To use another file, set the environment variable `BISON_EF_DBPATH`.

4. Open <http://localhost:5273> in a browser. You are redirected to `/obs` and should see the public timeline with the seeded observations. You can log in with one of the two seeded users: `edka@itu.dk` with the password `123456`, or `debloh@itu.dk` with the password `password`.

## How to run test suite locally

Run all commands from the root of the repository. The user secrets from the previous section must be set, because the integration tests start the application.

```bash
dotnet build
pwsh test/Bison.Razor.E2E.Tests/bin/Debug/net8.0/playwright.ps1 install chromium
dotnet test
```

`dotnet build` also creates the Playwright script that installs Chromium. Installing Chromium is only needed once. You do not need to start the application first. The integration tests start it in memory, and the end-to-end tests start it themselves on a free port with a new SQLite file and their own dummy GitHub values.

| Kind of test | What it tests | Location |
|----------|--------------------|---------------|
| Unit | The repositories, each test against a fresh in-memory SQLite database: `AuthorRepositoryTests`, `PostRepositoryTests`, `VoteRepositoryTests`, `ForgetMeRepositoryTests` | `test/Bison.Razor.Tests` |
| Integration | The whole application, started in memory with `WebApplicationFactory` and called with real HTTP requests: login, making observations, the "about me" page and the timelines (`LoginTests`, `MakeObservationTests`, `AboutMePageTests`, `TimelineApiTests`) | `test/Bison.Razor.Tests` |
| End-to-end | The real application in a headless Chromium browser controlled by Playwright: observations, comments and proposals, pictures, and accessibility against WCAG 2.1 A and AA with axe-core | `test/Bison.Razor.E2E.Tests` |

# Ethics

## License

We chose the MIT license for our software. The license text is in the file `LICENSE` in the root of the repository.

The Creative Commons licenses in Bison are a separate matter. Users choose one for each picture they upload, and they do not apply to our source code. The file `TaxonFilterWithRuntime.cs` in `src/Bison.Core/Dafny/Generated` is generated by the Dafny compiler from our `.dfy` specification. It was not written by an LLM.

## LLMs, ChatGPT, CoPilot, and others

**LLMs used.** GitHub Copilot in Visual Studio Code, ChatGPT (the newest free model), Claude Sonnet 5.5 and Claude Opus 5.5.

**When and how.** We used LLMs throughout development, mainly to write code, and also to explain errors and suggest fixes. Each group member used the tools individually. We specified a task by describing the issue and its acceptance criteria, and by pointing to the existing code it had to fit into. The diagrams in this report were made in Visual Paradigm with help from Claude Code.

The course asked us to register LLMs as co-authors of the commits with generated code. We did not do this for most of the project. The git history therefore does not show which commits contain LLM-generated code, and we cannot reliably reconstruct it. This section is our main record of LLM use.

**Validation.** We read code generated by an LLM before we committed it. Our CI workflows run on every pull request and every push to `main`. They verify the Dafny specification, build the solution, and run the unit, integration and end-to-end tests. The deployment workflow runs the unit and integration tests before it deploys. We also tested changes by hand in the running application.

**Helpfulness.** The LLMs were most useful for boilerplate and repetitive code. They produced working page models, Razor pages, repository and service methods, and tests. Because the generated code followed our existing structure, we could use most of it with small changes.

**Effect on speed.** Development was faster with LLMs. We saved time because we did not have to look up how to solve each specific problem. Reviewing and fixing generated code cost some time, but less than writing the code by hand.

**Reflection.** The LLMs also helped us learn. When they explained an error or a piece of generated code, we understood ASP.NET Core and Entity Framework Core better than from the error message alone. At the same time, our work shifted from writing code to reading and validating it. We spent more time on review than we expected, because generated code can look correct without being correct. We learned that an LLM does not remove the need to understand the code: we are still responsible for every line we merge.
