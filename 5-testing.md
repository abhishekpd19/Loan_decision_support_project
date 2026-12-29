# 5. Testing

**Lifecycle stage 5 of 6** | [Previous: Design](4-design.md) | [Next: Delivery](6-delivery.md)

This is the acceptance test plan. Results from the original project are not published here.

## Acceptance tests

Each test traces back to a requirement. The pass standard is set before the test is run.

| Test | Steps | Requirement | Passes when |
|---|---|---|---|
| T01 | Submit a complete, simple case | R01, R04, R23 | A suggestion appears within the agreed time |
| T02 | Submit a case with an unreadable statement | R02 | That item is named and the case stays pending |
| T03 | Replace the statement | R03 | Only the missing item was requested, and the check starts |
| T04 | Try to finalise a case with no human decision | R05 | It is blocked |
| T05 | Choose a different outcome and leave the reason empty | R08 | The case can't be closed |
| T06 | Follow a reason back to its evidence | R06, R07 | The document and rule version both open |
| T07 | Refer a case when no specialist is free | R09, R11 | It shows as having no owner and can be assigned |
| T08 | Check the applicant's status before sign-off | R14 | It says in review and gives nothing away |
| T09 | Decline a case the tool suggested approving | R16 | The notice gives the person's reason, not the tool's |
| T10 | Sign in without decision rights | R18 | The decision is refused and the attempt is logged |
| T11 | Make the tool fail during a check | R11 | The case moves to manual review and nothing is lost |
| T12 | Rebuild the story of a closed case | R15 | Every step, person and time is there |

## Fairness checks

These run **before** any real applicant is affected.

1. Compare suggestions for employed and self-employed applicants with similar finances.
2. Look at approvals, declines, referrals and waiting times, not just approvals.
3. Show group sizes, because small groups can mislead.
4. Investigate any difference above the agreed limit, and record what was decided.

## Who signs off

| Area | Signed off by |
|---|---|
| Screens and workflow | Underwriters and lending operations |
| Suggestions and reasons | Credit policy owner |
| Fairness | Model risk |
| Access and data | Information security |
