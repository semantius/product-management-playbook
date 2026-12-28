---
name: product-management-playbook
description: >-
  Build a free Product Management module on Semantius. Use for requests to
  build a Product Management, product roadmap, feature requests or customer
  feedback system, in any wording. Typical entities: Features, Products,
  Feedback Items, Contacts, Customers, Roadmap Items, Roadmaps, Releases,
  Initiatives, Objectives, Ideas, Feature Scores, Scoring Criteria, Release
  Notes, Requirements. Agent-first system of record: entities, relationships,
  roles, permissions, rules and business logic, from a data model driven by
  metadata.
---

# Product Management Playbook

Build a Product Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Feature backlog. Entities: Features, Products. Enums: Feature Type.
- Customer feedback. Entities: Feedback Items, Contacts, Customers. Enums:
  Feedback Category, Feedback Source.

**Common:**

- Roadmaps. Entities: Roadmap Items, Roadmaps, Features, Products. Enums:
  Roadmap Time Frame.
- Release planning. Entities: Releases, Features, Products. Enums: Release
  Type.
- Initiatives. Entities: Initiatives, Features.
- Objectives. Entities: Objectives, Products.
- Ideas. Entities: Ideas, Contacts. Enums: Idea Category.
- Prioritization scoring. Entities: Feature Scores, Scoring Criteria,
  Features.
- Release notes. Entities: Release Notes, Releases. Enums: Release Note
  Category.
- Requirements. Entities: Requirements, Features.

**Also available:**

- Product areas. Entities: Product Areas, Features, Products.
- Key results. Entities: Key Results, Objectives.
- Epics. Entities: Epics.
- Customer interviews. Entities: Customer Interviews, Contacts, Customers.
- Feedback insights. Entities: Insights, Customers, Features, Feedback
  Items.
- Competitors. Entities: Competitors.
- Delivery teams. Entities: Teams, Features.
- Status updates. Entities: Status Updates, Initiatives.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Product requirements documents. Entities: Product Requirements
  Documents.
- Feature dependencies. Entities: Feature Dependencies, Features.
- Customer segments. Entities: Customer Segments, Customers.
- Product metrics. Entities: Metric Values, Product Metrics, Products.
- Idea voting. Entities: Contacts, Idea Votes, Ideas.
- Launch checklists. Entities: Launch Checklist Items, Releases.
- Personas. Entities: Personas.
- Product strategy. Entities: Product Strategies.
- Beta programs. Entities: Beta Participants, Beta Programs, Contacts,
  Customers, Features.
- Release milestones. Entities: Release Milestones, Releases.
- Tags. Entities: Tags.
- Roadmap milestones. Entities: Roadmap Milestones, Roadmaps.
- Opportunities. Entities: Features, Opportunities.
- Product decisions. Entities: Product Decisions.
- Capacity planning. Entities: Effort Estimates, Features, Team
  Capacities, Teams.
- Launch checklist templates. Entities: Launch Checklist Items, Launch
  Checklist Templates, Launch Template Activities, Releases.
- Competitor feature comparison. Entities: Competitor Features,
  Competitors.
- Experiments. Entities: Experiments, Features.
- Research studies. Entities: Contacts, Customer Interviews, Research
  Studies.
- Product team roles. Entities: Product Team Members, Products.
- Business cases. Entities: Business Cases, Initiatives.
- Feedback forms. Entities: Feedback Form Answers, Feedback Form
  Questions, Feedback Forms, Feedback Items.
- Goal check-ins. Entities: Goal Check-ins, Objectives.
- Product lines. Entities: Product Lines.
- Strategic themes. Entities: Initiatives, Strategic Themes.
- Customer surveys. Entities: Contacts, Survey Answers, Survey Questions,
  Survey Responses, Surveys.
- Feature approvals. Entities: Feature Approvals.
- Document approvals. Entities: Document Approvals, Product Requirements
  Documents.
- Key result check-ins. Entities: Key Result Check-ins, Key Results,
  Objectives.
- Product risks. Entities: Product Risks.
- Release groups. Entities: Release Groups, Releases.
- Release templates. Entities: Release Milestones, Release Template
  Milestones, Release Templates, Releases.
- Idea themes. Entities: Idea Themes, Ideas.
- Stage reviews. Entities: Initiatives, Stage Reviews.
- Capacity scenarios. Entities: Capacity Scenarios, Effort Estimates,
  Scenario Team Capacities, Team Capacities, Teams.
- Prioritization sessions. Entities: Features, Prioritization Sessions,
  Scoring Criteria, Session Ratings.
- Comparison criteria. Entities: Comparison Criteria, Competitor Features,
  Competitors, Products.
- Launches. Entities: Launch Checklist Items, Launches, Releases.
- Research findings. Entities: Research Findings, Research Studies.
- Study participants. Entities: Contacts, Research Studies, Study
  Participants.
- Team members. Entities: Team Members, Teams.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Software Development (Products, Teams)
- Customer Support (Contacts, Customers, Products, Teams)
- Customer Relationship Management (Contacts, Customers, Products)
- Product Analytics
- Product Marketing (Contacts, Customers, Products)
- Product Design
- Pricing and Billing (Customers, Products)
- Financial Planning

Similar products: Aha! Roadmaps, airfocus, Jira Product Discovery,
Productboard, Craft.io, ProductPlan, ProdPad.

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Exchange with the development tracker (Features, Requirements): Send
  features and requirements to the engineering issue tracker and take their
  status back.
- Feedback from support conversations (Contacts, Feedback Items): Take in
  customer feedback from the help desk, email and chat tools.
- Customer data from the CRM (Contacts, Customers): Take customers and
  contacts with their revenue from the CRM, such as Salesforce.
- AI linking of feedback to features (Features, Feedback Items, Insights):
  Read new feedback with AI and suggest the features it belongs to.
- Feedback from chat and email (Feedback Items): Turn a team chat message
  or a forwarded email into a feedback item.
- Public idea portal (Idea Votes, Ideas): Give customers a web page where
  they submit ideas and vote without an account in the system.
- AI drafting of product texts (Features, Requirements): Let an AI model
  write a first draft of a feature description and its requirements.
- Published release notes (Release Notes): Publish release notes on a
  website or inside the product.
- Embedded designs from the design tool (Features): Show the current
  design from the design tool on the feature it belongs to.
- Interview recordings and transcripts (Customer Interviews): Take the
  recording of a video call from a tool such as Zoom and turn it into text
  for the interview.
- Published roadmap (Roadmap Items, Roadmaps): Publish a roadmap on a web
  page that people without an account can open.
- Metric values from analytics (Metric Values): Take values of product
  metrics from the product analytics tool on a schedule.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `product-management` ("Product Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Product requirements documents, Feature dependencies, Customer segments,
   Product metrics, Idea voting and 36 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Roadmaps, Release planning,
   Initiatives, Objectives, Ideas, Prioritization scoring, Release notes,
   Requirements), and apply any feature choices already named in the
   request. Also available features (Product areas, Key results, Epics,
   Customer interviews, Feedback insights, Competitors, Delivery teams,
   Status updates) are included only when the request or questionnaire
   chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Product Management" with slug `product-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write
   `product-management-automations-requirements.md` with the implementation
   notes whose entities are all in the module now, in the folder you work
   in, or hand it to the user as a file when there is none. Leave out every
   note with an entity that was not built. For each one: what has to happen,
   the entities it works with, how the work is done by hand until then, and
   what is to be decided (the tool, the connection, how often). Set nothing
   up and ask nothing. When no note is left, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
