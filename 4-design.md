# 4. Design

**Lifecycle stage 4 of 6** | [Previous: Requirements](3-requirements.md) | [Next: Testing](5-testing.md)

First I decided where AI should be used at all. Then I designed the screens around that.

## Where AI fits

I took seven common customer complaints and asked of each: how often does it happen, how much judgement does it need, what does a mistake cost, and can the result be explained?

| Complaint | Verdict | Why |
|---|---|---|
| The decision takes too long | **AI with human checks** | The first check is frequent and repeatable, but a wrong decision can cost someone credit |
| Self-employed people are referred more | **AI with human checks** | AI can summarise complex accounts. It could also repeat past bias, so it must be tested first |
| Nobody tells me what is happening | **Fix the process** | Updates follow known events. Simple rules are cheaper and more reliable |
| I'm asked for the same documents again | **Fix the process** | This needs one shared case, not AI |
| I was declined with no real reason | **AI with human checks** | AI can draft clear wording from confirmed facts. An underwriter approves it |
| I needed to talk to someone about a bereavement | **Keep it human** | It needs care and judgement. Automation should only help the person get through quickly |
| I nearly went to another lender | **Fix the process** | Old cases need an owner and a date for the next step |

### Main risks and controls

| Risk | Control | Requirements |
|---|---|---|
| Underwriters accept every suggestion without thinking | Show the evidence, make disagreeing easy, and track how often it happens | R05, R07, R08 |
| The tool repeats past bias | Test on similar cases before the pilot, then compare groups over time | R17 |
| A reason sounds right but is wrong | Link every reason to evidence and a rule. A person approves customer wording | R07, R16 |
| The tool fails or is offline | The case goes to the manual queue | R11 |

A higher referral rate for one group does not prove unfair treatment on its own, because the cases may differ. It is a reason to compare similar cases and look closer.

### UK rules that shaped the design

- **Automated decisions.** Section 80 of the [Data (Use and Access) Act 2025](https://www.legislation.gov.uk/ukpga/2025/18/section/80) replaced Article 22 of the UK GDPR, and has been [in force since 5 February 2026](https://www.legislation.gov.uk/uksi/2026/82). It sets safeguards for significant decisions made with no meaningful human involvement. This design keeps a person in every decision, and that person must do a real review rather than click through.
- **Consumer Duty.** The [FCA's rules](https://www.fca.org.uk/firms/consumer-duty/about) expect firms to deliver good outcomes for retail customers and avoid foreseeable harm. That supports clear decline reasons, timely updates and access to a person.

This is a business analyst's reading, not legal advice. A real project would confirm it with compliance and legal teams.

## Wireframes

Four low-detail screens that follow one invented case, DEMO-01. The small codes, such as R02, link each part to a [requirement](3-requirements.md).

### Apply

![Loan application form with a list of evidence and its status](wireframe-1-apply.png)

The evidence list says exactly what needs replacing, so the applicant doesn't send everything again.

### Work queue

![Queue of five cases showing the tool's suggestion and the human decision](wireframe-2-queue.png)

The tool's suggestion and the human decision are in **separate columns**, so nobody mistakes one for the other. Cases with no owner or no result stay on the list.

### Case review

![Case review screen with the reason, the evidence and the decision form](wireframe-3-review.png)

The reason sits beside the evidence, so the underwriter can check it before deciding. Disagreeing with the tool needs a written reason.

### Application status

![Applicant status page in three states: being reviewed, approved and declined](wireframe-4-status.png)

The applicant never sees the tool's suggestion. A declined applicant gets the main reason and a way to question it.
