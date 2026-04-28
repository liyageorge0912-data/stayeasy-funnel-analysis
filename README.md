## Background

StayEasy is a travel booking app that allows users to search and book hotels across 3 categories:

- City Breaks
- Beach stays
- Business Travel

Users can book either as a **Guest** (no saved payment details) or as a registered **Member** with saved payment details.

In early 2024, the product team noticed a sharp decline in booking completion rates. Senior leadership wants to understand:

1. Is the drop real or a measurement artefact?
2. What is causing it ? is it a product problem, a segment problem, or something else?
3. What should the product team do about it?

---

## The Funnel

StayEasy's booking journey has 3 stages:

1. **Search Performed**: user searches for a hotel
2. **Property Viewed**: user opens a specific listing
3. **Booking Completed**: user completes payment and receives confirmation

---

## Dataset

| Field | Description |
| --- | --- |
| ACTION | Name of the funnel event. One of: Search Performed, Property Viewed, Booking Completed |
| EVENT_DATE | Date the event occurred |
| USER_ID | Unique identifier for each user |
| BOOKING_CATEGORY | Type of stay: City_Break, Beach, Business_Travel |
| PLATFORM | Device used: iOS, Android, Web |
| ACCOUNT_TYPE | Guest (no saved details) or Member (registered account) |

*Note: The dataset is synthetic. All anomalies are intentional insights, not data errors.*

---

## Overall Funnel

| Stage | Count | Conversion |
| --- | --- | --- |
| Search Performed | 50,000 | — |
| Property Viewed | 34,224 | 68.4% of searches |
| Booking Completed | 17,569 | 51.3% of viewed · 35.1% overall |

The biggest drop is at **Property Viewed to Booking Completed** (51.3%). Search → Property Viewed is healthy at 68.4% and stays stable throughout. Users are browsing normally; the failure is at the payment step.

---

## Weekly Trend

Plotting Property Viewed to Booking Completed rate week by week reveals a sharp drop at **week 9** that persists for the remainder of the data window.

Search to Property Viewed stays completely flat throughout, confirming this is not a discovery or browsing problem. Users are finding properties, opening listings, and then failing to complete payment.

The drop is sudden and sustained, not gradual. This points to a specific release or change at week 9, not a slow product degradation.

---

## Finding 1: The drop is real and isolated to Guest users

Splitting by account type before and after week 9:

| Period | Account Type | Property Viewed | Booking Completed | Rate |
| --- | --- | --- | --- | --- |
| Pre week 9 | Guest | 11,961 | 7,285 | 60.9% |
| Pre week 9 | Member | 9,062 | 5,410 | 59.7% |
| Post week 9 | Guest | 7,483 | 1,483 | **19.8%** |
| Post week 9 | Member | 5,718 | 3,391 | 59.3% |

Pre week 9, Guest and Member users converted at almost identical rates (60.9% vs 59.7%). From week 9, Member conversion stayed completely flat at 59.3% while **Guest conversion collapsed to 19.8%,a 41-point drop.**

This rules out a mix shift or seasonal effect. Something broke specifically at the point where Guest users enter their payment details. Members bypass this step entirely using saved cards, which is why they were completely unaffected.

---

## Finding 2: The Web is disproportionately broken

Splitting by platform before and after week 9:

| Period | Platform | Property Viewed | Booking Completed | Rate |
| --- | --- | --- | --- | --- |
| Pre week 9 | iOS | 8,238 | 5,008 | 60.8% |
| Pre week 9 | Android | 7,395 | 4,467 | 60.4% |
| Pre week 9 | Web | 5,390 | 3,220 | 59.7% |
| Post week 9 | iOS | 5,312 | 2,105 | 39.6% |
| Post week 9 | Android | 4,677 | 1,875 | 40.1% |
| Post week 9 | Web | 3,212 | 894 | **27.8%** |

All three platforms converted at ~60% pre week 9. No platform difference before the bug. Post week 9, iOS and Android dropped by ~20 points each. Web dropped by **32 points,** significantly worse than mobile.

On mobile, users see a partial error and can retry. On the Web, the 3D Secure redirect breaks silently, and users are dropped back to the search screen with no message or explanation. A partial fix deployed in week 12 recovered the mobile, but Web had no fix within the data window.

---

## Finding 3 : Booking category is a confounding variable, not a root cause

The booking category appeared to tell a different story:

| Period | Category | Rate |
| --- | --- | --- |
| Pre week 9 | Beach | 60.2% |
| Pre week 9 | Business Travel | 63.5% |
| Post week 9 | Beach | **24.9%** |
| Post week 9 | Business Travel | 55.3% |

Beach looked the worst hit. Business Travel barely moved. This looks like a stay-type problem but it isn't.

Beach is **82%, Guest users**. Business Travel is **78% Member users**. Once you filter to Guest users only, all three booking categories collapse to the same rate (19–23%) post week 9. The booking category effect disappears entirely. It was always a Member vs Guest story. Booking category was a confounding variable, not a root cause.

---

## Recommendations

**1. Immediate: fix the 3D Secure flow on the Web**

Web Guest users are completing at ~4% post week 9 with no fix in the data window. This is the highest priority. Web has the largest volume of Guest users and zero recovery, while mobile partially recovered in week 12.

**2. Short term: surface a clear error message when payment fails**

Users are currently dropped back to the search screen silently with no explanation. A clear error message with a retry prompt would recover a meaningful share of drop-off even before the underlying bug is fully fixed.

**3. Medium term: incentivise Guest users to register**

Members were completely unaffected because saved cards bypass 3D Secure entirely. This bug exposed a structural vulnerability — any future payment issue will always hit Guests hardest. Prompting Guest users to save their details after a successful booking reduces this risk long-term.

**4. Monitoring: track Guest and Member completion rates separately**

The blended conversion rate (51.3% overall) masked the severity of this drop. Guest vs Member should be a permanent split in the team's weekly dashboard, a 41-point drop in Guest completion should never be invisible at the top level.
