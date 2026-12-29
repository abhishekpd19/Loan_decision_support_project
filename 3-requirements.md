# 3. Requirements

**Lifecycle stage 3 of 6** | [Previous: Discovery](2-discovery.md) | [Next: Design](4-design.md)

25 user stories: 20 Must, 3 Should and 2 Won't for this release. The same list is in [requirements.csv](requirements.csv), ready to import into Jira or open in Excel.

**Source** links each story to a numbered pain point on the [process map](2-discovery.md), to the risk review, or to the scope agreed at [initiation](1-initiation.md).

## How I prioritised

- **Must:** the pilot would be unsafe, or would not work, without it.
- **Should:** it fixes a real customer problem, but staff can cover the gap by hand during a pilot.
- **Won't:** left out on purpose, and written down so nobody assumes it is coming.

Most stories are Musts because a lending pilot needs its controls from day one. If time ran short I would first cut the size of the pilot, not the controls.

## Assessment

### R01 Start when the case is ready

**Must** | Source: P2

As an underwriter, I want the first check to run as soon as the evidence is in, so that cases don't sit waiting to be allocated.

- **Given** a personal loan case has all required evidence
- **When** it reaches the tool
- **Then** the check starts and the result is saved to that case

### R02 Show what is missing

**Must** | Source: P1

As a lending operations colleague, I want to see which items are missing or can't be used, so that I can fix the gap before the case is assessed.

- **Given** a required item is absent or unreadable
- **When** I open the case
- **Then** I see that item named, and the case stays pending

### R03 Pick up where the case left off

**Must** | Source: P1, P5

As an applicant, I want new evidence to be added to my existing application, so that I don't have to send everything again.

- **Given** my case is waiting for two items
- **When** I supply one of them
- **Then** it is linked to my case and only the other item is still requested

### R04 Suggest an outcome

**Must** | Source: P3

As an underwriter, I want an approve, decline or refer suggestion with a risk band, so that I know where to focus my review.

- **Given** a case has been assessed
- **When** I open it
- **Then** I see the suggestion and the band, shown apart from the final decision

### R23 Be quick

**Must** | Source: P2

As a lending operations manager, I want simple cases checked in seconds, so that underwriters can start sooner.

- **Given** a complete, simple case under agreed test load
- **When** it is assessed
- **Then** the time meets the agreed target, reported apart from human review time

## Human decision

### R05 Keep the decision with a person

**Must** | Source: P3

As an underwriter, I want to make the final decision on every case, so that a qualified person stays accountable.

- **Given** the tool has made a suggestion and nobody has signed it off
- **When** anything tries to finalise the case
- **Then** it is blocked and the case stays open

### R06 Explain the suggestion

**Must** | Source: P3

As an underwriter, I want a plain-English reason with every suggestion, so that I can judge whether it makes sense.

- **Given** the tool suggests any outcome
- **When** I read the reason
- **Then** it names the main factors without codes or jargon

### R07 Trace the reason to evidence

**Must** | Source: P3

As an underwriter, I want to open the evidence and policy rule behind a reason, so that I can challenge a weak suggestion.

- **Given** a reason mentions uneven income
- **When** I follow the reference
- **Then** I reach the document and the version of the rule that was used

### R08 Disagree with the tool

**Must** | Source: P3

As an underwriter, I want to choose a different outcome and say why, so that my judgement counts and is recorded.

- **Given** I choose an outcome the tool did not suggest
- **When** I try to record it without a reason
- **Then** I am asked for one and the case stays open

## Referral

### R09 Send referrals to the right person

**Must** | Source: P4

As an underwriter, I want complex cases to go straight to a specialist, so that they don't wait in a general queue.

- **Given** a case meets the referral rules
- **When** it is referred
- **Then** it is assigned with a reason and a time

### R10 Show who has the case

**Must** | Source: P2, P4

As a lending operations colleague, I want to see the owner, status and next step, so that I can answer questions without chasing colleagues.

- **Given** a case has been referred
- **When** I open it
- **Then** I see the owner, the last update and the next step

### R11 Never lose a case

**Must** | Source: P4

As a lending operations manager, I want failed checks and unassigned referrals to stay visible, so that someone picks them up.

- **Given** a check fails or no specialist is free
- **When** I open the queue
- **Then** the case is listed with the problem and a way to assign it

### R12 Keep evidence in one place

**Must** | Source: P2, P5

As a senior underwriter, I want all evidence on the referred case, so that I don't ask for things we already hold.

- **Given** a case is referred to me
- **When** I open it
- **Then** I see the documents, credit file and referral reason together

### R13 Ask once

**Should** | Source: P5

As an applicant, I want all outstanding questions in one request, so that I'm not contacted again and again.

- **Given** a reviewer has three open questions
- **When** they contact me
- **Then** I receive one request listing all three

## Customer updates

### R14 Tell applicants where they are

**Must** | Source: P6

As an applicant, I want to know when my case is received, in review or decided, so that I don't have to ring for an update.

- **Given** the tool has made a suggestion but no person has decided
- **When** I check my status
- **Then** it says in review and does not hint at the suggestion

### R16 Give a useful decline reason

**Must** | Source: P6

As an applicant, I want a clear reason if I am declined, so that I understand it and can correct mistakes.

- **Given** an underwriter has declined my loan
- **When** I read the notice
- **Then** the reason matches the human decision, even if the tool suggested something else

### R19 Offer a person to talk to

**Should** | Source: P6

As an applicant, I want to reach a trained person at any stage, so that I can get help when my situation is difficult.

- **Given** I am applying or waiting
- **When** I choose to talk to someone
- **Then** I am given a contact route and my case reference goes with me

### R20 Question a decision

**Should** | Source: P6

As an applicant, I want to ask about a decision or correct my details, so that mistakes can be put right.

- **Given** I have received a decision
- **When** I report wrong information
- **Then** it goes to an authorised team and stays linked to my case

## Trust and control

### R15 Keep a full history

**Must** | Source: P3

As a compliance reviewer, I want to follow a case from suggestion to decision, so that I can show how the outcome was reached.

- **Given** a case has been decided
- **When** I open its history
- **Then** I see each event, person, time, reason and rule version in order

### R17 Watch for unfair patterns

**Must** | Source: Risk review

As a model risk reviewer, I want to compare outcomes between applicant groups over time, so that I can spot and investigate unfair treatment.

- **Given** outcomes exist for employed and self-employed applicants
- **When** I run the report
- **Then** I see rates and group sizes for each, using the same definitions every time

### R18 Limit access by role

**Must** | Source: Risk review

As an information security owner, I want each role to see and do only what it needs, so that applicant data stays protected.

- **Given** a user without decision rights opens a case
- **When** they try to record an outcome
- **Then** it is refused and the attempt is logged

### R21 Control policy changes

**Must** | Source: Risk review

As a credit policy owner, I want to approve changes to lending rules before they apply, so that every case is assessed under rules we agreed.

- **Given** a rule change is saved as a draft
- **When** a new case arrives
- **Then** the approved version is still used

## Scope

### R22 Start with personal loans

**Must** | Source: Scope

As a product owner, I want the pilot limited to agreed personal loans, so that we can learn from a small, fast product.

- **Given** an application is outside the pilot rules
- **When** it arrives
- **Then** it follows the normal process

### R24 Leave mortgages for later

**Won't (this release)** | Source: Scope

As a product owner, I want mortgages kept out of this release, so that we prove the approach first.

- **Given** a mortgage application arrives
- **When** it is received
- **Then** it follows the existing mortgage process

### R25 Leave payments with the bank

**Won't (this release)** | Source: Scope

As a lending operations manager, I want payments to stay in existing systems, so that the tool only supports decisions.

- **Given** a loan has been approved
- **When** funds are due
- **Then** the bank's own process releases them

## Questions still open

A real build could not start until the lender answered these:

1. What is the target time for a simple case, and when does the clock start?
2. Which evidence is required for each type of applicant?
3. Who owns a referral when no specialist is free?
4. Which applicant groups can be compared, and how large must a group be?
5. How long are decision records kept?
