# Can an applicant find the deadline after launch?

This fictional U.S. college example combines two illustrative technical checks with a developer's inspection of the complete page source. No customer data or live scan was used.

## Evidence supplied by the agency

The admissions team confirmed that the fall priority deadline is March 1 and should be available even when scripts fail. The developer mapped the old admissions page to the new one. Both checks used the same method, one page and a 100-point scale.

| Observation | January 12, before launch | January 15, after launch |
| --- | --- | --- |
| Technical score | 78 | 86 |
| Complete initial HTML, checked by the developer | “Priority applications close March 1.” | “Apply for fall admission.” The developer confirmed that no priority date appeared anywhere in the initial HTML. |
| Page after scripts ran | “Priority applications close March 1.” | “Priority applications close March 1.” |
| Crawler rules for the admissions page | Googlebot allowed | Googlebot allowed |
| Organization markup | Name only | Name and official website, matching the page |

## Client brief

**Can applicants still find the priority deadline?** Yes, when the page scripts load. Anyone reading the initial page alone now misses March 1. Restore that date in the admissions text delivered with the page.

The replacement page gained **8 points**, from 78 on January 12 to 86 on January 15. That gain does not tell us whether the deadline is easy to find.

| Finding | Before | After | Why it matters |
| --- | --- | --- | --- |
| Priority date in initial HTML | March 1 | Missing | A reader that skips scripts loses the date. |
| Priority date after scripts run | March 1 | March 1 | Visitors with working scripts still see the correct date. |
| Googlebot permission | Allowed | Allowed | Access rules remained unchanged. Actual visits are unknown. |
| Organization details | Name | Name and website | The new field agrees with the page. Keep it. |

### Next steps

| Priority | Suggested owner | Action | How to verify |
| --- | --- | --- | --- |
| 1 | Web developer | Render the priority date alongside the application link in the initial response, using the same content field as the interactive page. | With scripts disabled, the page shows “Priority applications close March 1.” next to the application link. |
| 2 | Admissions editor | Confirm the published deadline against the approved calendar. | The calendar and both versions of the page show the same date, with no conflicting dates. |

**Evidence to bring to the next review** — a dated copy of the corrected initial HTML showing the deadline beside the application link. This comparison cannot establish whether a search engine or an AI assistant cited the page.
