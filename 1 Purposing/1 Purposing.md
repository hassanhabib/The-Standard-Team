# Purpose

Every engineering team is responsible for defining and clarifying their purpose. A purpose for every team is the compass that guides the team and ensures they stay on track.
Engineering teams should not identify their purposes as means. For instance, making profits is not a purpose in and of itself. But rather means to achieve higher aspects and bigger goals.
The ultimate purpose for every engineering team is to contribute to the survival of the humankind, it’s evolution and fulfillment. A team of engineers that keeps this purpose as their north start is destined to create the highest impact in their lifetimes and after.
But the purposing process requires intentional, systematic and deliberate efforts to define the material purpose. For instance, a team of engineers working on a restaurant software have to incorporate the fact that building efficient software falls directly into wading out someone’s hunger. The human impact is what connects us at the end of the day.
Purposing requires chasing the human impact regardless of whether it’s direct or indirect. For instance, building software for the turbo-machinery industry requires thinking about the people the software impacts. Building a simple human-machine-interface (HMI) will result in saving the workers who are going to be using the software’s time. Making their work environment safer. Expediting the production process therefore these workers become more productive.
Any software out there built to cause humans harm in terms of destruction, spreading misinformation, scamming people or replacing their daily jobs with automated processes without offering an alternative is a software that aims to the destruction of the humankind, it’s devolution and depression.
As software engineers we must always consider the human aspect of what we build. How does it largely impact beyond our immediate family but looking beyond that horizon and ensuring we are building healthy, productive software.

The purposing process requires these main aspects to be considered.
1.	Overall Purpose
2.	Scenarios
3.	Features
4.	User Stories
5.	Tasks
6.	Defects

The Standard Team is to clearly understand and define each and every aspect of the aforementioned points. 

## 1.0 Overall Purpose
The overall purpose of every project is what defines the boundaries of the project. For instance, if we are building a Bakery system, we need to define the following aspects:
-	Nature of the business
-	Goals of the business
-	Future considerations

### 1.0.0 Business Nature
The nature of the business is what defines what the business is. Our Bakery system would define it’s nature as follows:
A bakery is an establishment that produces and sells flour-based food baked in an oven such as bread, cookies, cakes, pastries, and pies.

### 1.0.1 Business Goals
Deliver the highest quality of bakeries to as many customers as possible.

### 1.0.2 Future Considerations
Expanding to become a nation-wide bakery business selling across the country.

These above three aspects should help the engineering team understand the nature, goals and potential growth of the business to ensure they build software that can support that expansion.
For instance, knowing that one of the goals of the business is that it will be nation-wide will help engineers determine whether to build a simple POS system running as a desktop application or a web application with mobile app capability to help customers order on-the-go as fast and as simple as possible.

## 1.1 Scenarios
Now that we have clarified the overall purpose of the business, we start going into scenarios where we talk about higher-level goals of achieving these purposes. Let’s talk about that.

Scenarios of any business are not meant to be technical. But they can dive into that level if needed. You shouldn’t expect any technical language in any given scenario unless the business itself is technical. Every scenario needs to fulfil the following aspects:
-	Actors (Given)
-	Interactions (When)
-	Outcomes (Then)

Here’s an example for a scenario:
<br/><b>GIVEN</b> a customer of ABC Bakery
<br/><b>WHEN</b> I want to order a pie
<br/><b>THEN</b> I should be able to place the order from home

This is an overall scenario that highlights the actor – which is the customer of the bakery. And the interactions which in case is the urge/intention to order a pie. Then the outcome which is the ability to order a pie online.
This scenario outlines the actions, the trigger (the interaction) and then the outcome. It’s a very high-level requirement as it doesn’t define API endpoints, certain user interface or anything of that nature.
Scenarios needs to always stay with the end-users, the actual customers of the product. And what they do and the outcomes they expect out of the software.
Scenarios sometimes can hand-over to each other. The above scenario is a high-level scenario that can be followed by this scenario here:

<br/><b>GIVEN</b> a customer of ABC Bakery
<br/><b>GIVEN</b> I order a pie online
<br/><b>GIVEN</b> I should receive it within 5 minutes timeframe

This scenario here added up on top of the previous one. It’s already established that customers can order online. Now we have a new scenario that is marketable to everyone where we can say: “We deliver our pies in less than 5 minutes guaranteed!”
Think about your outcomes as something that can be advertised on TV for everyone including non-technical people. What do they care about in terms of outcomes? That’s where these scenarios live.

Here’s a bunch of other examples for reference:

<br/><b>GIVEN</b> a cooker of ABC Bakery
<br/><b>GIVEN</b> I need to see pending orders
<br/><b>GIVEN</b> I should be able to view all my pending orders

<br/><b>GIVEN</b> a manager of ABC Bakery
<br/><b>GIVEN</b> I need to monitor the progress of my business
<br/><b>GIVEN</b> I should be able to see all activity of my business 

The overall theme here is generic overall results. The cooker wants to be able to view all the incoming pending orders. The manager wants to see all activities on the business. Nothing technical or specific to how this is going to be implemented.
More details are welcomed at this level. Scenarios are written in face-to-face meetings with customers. They are raw requirements not yet broken down into features, stories or tasks.

## 1.2 Breakdown
Once the scenarios are clear, we break the project down until every piece of work is a task one engineer can pick up. Every project is broken down into the same levels:

```
Project
  |-- Milestone                      (one or more per project)
        |-- Feature                  (one or more per milestone)
        |     |-- 0. Requirements
        |     |-- 1. Architecture    (optional)
        |     |-- 2. Design UI/UX    (optional)
        |     |-- 3. Platforms       (one or more: API, web, mobile)
        |     |     |-- Story        (only when there is more than one path)
        |     |           |-- Task
        |     |-- 4. Automation      (optional)
        |-- Feedback                 (as needed)
        |     |-- Platforms          (one or more: API, web, mobile)
        |     |     |-- Fix          (for the developer)
        |     |-- Automation         (tests every platform that was fixed)
        |-- KTLO                     (as needed)
              |-- Platforms          (one or more: API, web, mobile)
                    |-- Fix          (for the developer)
                    |-- Verification (for the tester)
```

Every item belongs to exactly one parent.

| Level | What it is | Example |
|-------|------------|---------|
| Project | The whole system, bounded by its overall purpose. | ABC Bakery |
| Milestone | A group of features that together reach a meaningful goal for the business. | Employee Onboarding |
| Feature | A capability we want to enable for the business, or for the developers in the Setup milestone. | Employee Invites |
| Feedback, KTLO | Work on what is already built, in its own lane next to the features. | FEEDBACK: Invite Is Sent Twice |
| Feature item | One of the five kinds of work under a feature: requirements, architecture, design UI/UX, a platform or automation. | MOBILE: Employee Invites |
| Story | One path an actor can take through the feature on a platform. | STORY: Send Invite |
| Task | One piece of Standard work, in one category. | `FOUNDATIONS: Add Invite` |

### 1.2.0 Projects
A project is defined by its overall purpose: the nature of the business, its goals and its future considerations (see 1.0). Anything outside of that purpose is outside of the project.

### 1.2.1 Milestones
A milestone is named after the goal it reaches, not after a date or a technical layer. "Employee Onboarding" is a milestone. "Finish The Database" is not, because it means nothing to the business on its own.

The one exception is the first milestone of every project, which is Setup. Its features are for the developers of the project rather than for its customers, such as "CI/CD" and "Trigger On PR". Setup holds the work that no business feature owns, such as INFRA, PROVISIONS and RELEASES tasks. Setup is broken down through the same levels as any other milestone.

### 1.2.2 Features
A feature names a capability, such as "Employee Invites". It is not a user story. A feature can hold several stories, and it can span several platforms.

### 1.2.3 Under Every Feature
Five kinds of items sit one level below the feature, in this order:

| Order | Item | What it holds | Required |
|-------|------|---------------|----------|
| 0 | REQUIREMENTS | What the business needs from the feature, and the paths its actors take. | Yes |
| 1 | ARCHITECTURE | How the feature is structured, and how its services and platforms work together. | Optional |
| 2 | DESIGN UI/UX | What the user sees and how they move through it. | Optional |
| 3 | Every platform | The implementation, with one item for each platform the feature needs, such as API, WEB or MOBILE. | At least one |
| 4 | AUTOMATION | The automated tests that prove the feature works from end to end. | Optional |

Each item carries the name of the feature: `[ITEM]: [Feature Name]`, e.g. `REQUIREMENTS: Employee Invites` or `MOBILE: Employee Invites`. There is no item called "Platforms": each platform is its own item.

An optional item is left out when the feature doesn't need it. For instance, a feature that runs without a user interface has no DESIGN UI/UX.

### 1.2.4 Stories
A user story describes one path through the feature: an actor, an interaction and an outcome.

<br/><b>GIVEN</b> a manager of ABC Bakery
<br/><b>WHEN</b> I invite a new employee
<br/><b>THEN</b> the employee should receive the invite

Where the story lives depends on how many paths the feature has on a platform:

- **One path:** the platform item is the story. Its tasks go directly under it.
- **More than one path:** each path becomes its own story under the platform item, and the tasks go under the stories.

This is decided for each platform on its own. The same feature can have stories on mobile and none on web.

### 1.2.5 Tasks
A task is where The Standard begins. Every task falls under one of the categories in the Category List (see 4.1.1.3), such as REQUIREMENTS, DESIGN, UI/UX, DATA, BROKERS, FOUNDATIONS, PROCESSINGS, ORCHESTRATIONS, CONTROLLERS, VIEWS, COMPONENTS and PAGES.

Tasks are named the same way as pull requests: `[CATEGORY]: [Description Of Work]`, e.g. `BROKERS: Insert Invite`. Work that needs two categories is two tasks.

### 1.2.6 Feedbacks And KTLO
Not all work is a new feature. Work on what is already built has two lanes of its own, next to the features:

| Lane | What it holds | Example |
|------|---------------|---------|
| FEEDBACK | What we learn from people using what we built, such as defects, small improvements and requests to correct something. | An employee receives the same invite twice. |
| KTLO | Keep The Lights On. The work we do to maintain the system, without changing what it does. | The keys of the API need to be rotated. |

Each item is named after its lane: `[LANE]: [Description]`, e.g. `FEEDBACK: Invite Is Sent Twice`. It belongs to the milestone it will be delivered in.

Just like a feature, each item targets one or more platforms, and each platform is its own item: `API: Invite Is Sent Twice`. What goes under the item depends on its lane.

**FEEDBACK** explains the problem, and has two kinds of work under it:

- **Fix:** the developer's task, under the platform it belongs to, e.g. `MEDIUM FIX: Send Invite Once` under API.
- **Automation:** one AUTOMATION item for the whole feedback, e.g. `AUTOMATION: Invite Is Sent Twice`. It targets every platform that was fixed, so the same problem does not come back on any of them.

A FEEDBACK is done when every fix is done and its automation passes.

**KTLO** has two tasks under every platform it targets:

- **Fix:** the developer makes the change, e.g. `MINOR FIX: Replace API Keys`.
- **Verification:** the tester confirms that the change works on that platform, e.g. `VERIFICATION: API Accepts Only New Keys`.

A KTLO is done when every platform it targets is both fixed and verified.

### 1.2.7 Statuses
Every task has one of four statuses:

| Status | What it means |
|--------|---------------|
| TO DO | Nobody has started the task yet. |
| IN PROGRESS | Someone is working on the task now. |
| BLOCKED | The task has started, but it can't continue until something else is done. |
| DONE | The work is complete and nothing is left to do on the task. |

There is no "Ready For Testing" status, because testing does not wait for the implementation to start. Automation and verification tasks are built against the contract, which is what the team agreed goes in and what comes out. Once the tests are built, the task is BLOCKED until the implementation is DONE.

Here is how a developer's task and a tester's task move side by side:

| Step | `CONTROLLERS: POST Invite` | `ACCEPTANCE: Send And See Invite` |
|------|----------------------------|-----------------------------------|
| The contract is agreed | TO DO | TO DO |
| Both tasks are being built | IN PROGRESS | IN PROGRESS |
| The tests are built, the implementation is not | IN PROGRESS | BLOCKED |
| The implementation is finished | DONE | IN PROGRESS |
| The tests pass | DONE | DONE |

### 1.2.8 Example
In this feature, managers send invites from the web or from their phones, and employees see their invites on their phones. Mobile and API have two paths, so they have stories. Web has one path, so its tasks sit directly under it.

```
PROJECT: ABC Bakery
  |-- MILESTONE: Setup
  |     |-- FEATURE: CI/CD
  |     |-- FEATURE: Trigger On PR
  |-- MILESTONE: Employee Onboarding
        |-- FEATURE: Employee Invites
              |-- REQUIREMENTS: Employee Invites
              |     |-- REQUIREMENTS: Send And See Invites
              |-- ARCHITECTURE: Employee Invites
              |     |-- DESIGN: Invite Services
              |-- DESIGN UI/UX: Employee Invites
              |     |-- UI/UX: Invite Screens
              |-- API: Employee Invites
              |     |-- STORY: Send Invite
              |     |     |-- DATA: Add Invite Model
              |     |     |-- BROKERS: Insert Invite
              |     |     |-- FOUNDATIONS: Add Invite
              |     |     |-- CONTROLLERS: POST Invite
              |     |-- STORY: See Invite
              |           |-- BROKERS: Select Invite By Id
              |           |-- FOUNDATIONS: Retrieve Invite By Id
              |           |-- CONTROLLERS: GET Invite By Id
              |-- WEB: Employee Invites
              |     |-- BROKERS: Post Invite
              |     |-- FOUNDATIONS: Add Invite
              |     |-- VIEWS: Add Invite View
              |     |-- COMPONENTS: Invite Form
              |     |-- PAGES: Invite Page
              |-- MOBILE: Employee Invites
              |     |-- STORY: Send Invite
              |     |     |-- BROKERS: Post Invite
              |     |     |-- FOUNDATIONS: Add Invite
              |     |     |-- VIEWS: Add Invite View
              |     |     |-- PAGES: Send Invite Page
              |     |-- STORY: See Invite
              |           |-- BROKERS: Get Invite By Id
              |           |-- FOUNDATIONS: Retrieve Invite By Id
              |           |-- VIEWS: Retrieve Invite View
              |           |-- PAGES: See Invite Page
              |-- AUTOMATION: Employee Invites
                    |-- ACCEPTANCE: Send And See Invite
```

After the feature is released, the other lanes in the same milestone could look like this:

```
MILESTONE: Employee Onboarding
  |-- FEEDBACK: Invite Is Sent Twice
  |     |-- API: Invite Is Sent Twice
  |     |     |-- MEDIUM FIX: Send Invite Once
  |     |-- MOBILE: Invite Is Sent Twice
  |     |     |-- MINOR FIX: Disable Send Button While Sending
  |     |-- AUTOMATION: Invite Is Sent Twice
  |           |-- ACCEPTANCE: API Sends Invite Once
  |           |-- ACCEPTANCE: Mobile Sends Invite Once
  |-- FEEDBACK: Show When Invite Was Sent
  |     |-- WEB: Show When Invite Was Sent
  |     |     |-- MINOR FIX: Add Sent Date To Invite
  |     |-- AUTOMATION: Show When Invite Was Sent
  |           |-- ACCEPTANCE: Web Shows Sent Date
  |-- KTLO: Rotate API Keys
        |-- API: Rotate API Keys
              |-- MINOR FIX: Replace API Keys
              |-- VERIFICATION: API Accepts Only New Keys
```
