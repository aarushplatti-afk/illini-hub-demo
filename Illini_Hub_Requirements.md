# Illini Hub: Demo Website Requirements

**Team:** Jesse Sheintsvit, Krish Gupta, Aarush Latti
**Course:** TE 200 Idea Fair

## 1. Overview

Illini Hub pulls the academic platforms a UIUC student relies on into one personalized to-do list and calendar. The full product is a mobile app. This file covers a **demo website** that shows how it would work.

### Problem
Coursework is scattered across Canvas, PrairieLearn, Gradescope, WebAssign and other platforms. Assignments on third-party sites aren't always mirrored to Canvas, so students have to build their own to-do list and can miss work they didn't know existed.

### Target users
Primarily lowerclassmen in Grainger Engineering.

### Intended impact
- Fewer missed deadlines
- Less time spent checking multiple sites

## 2. Product concept (full app, not built in the demo)

- Users connect their academic accounts after installing
- Platforms with an available API are integrated directly
- Platforms without one are read by an AI layer that extracts title, due date and course
- Assignments, quizzes and exams merge into one list, enhanced with AI

## 3. Demo scope

| In scope | Out of scope |
|---|---|
| Clickable single-page web app | Real platform integrations |
| Invented sample data | Real logins or student data |
| Simulated sync and AI extraction | Live AI calls |
| Phone and laptop layouts | Native iOS or Android app |
| | Backend or database |

## 4. Functional requirements

**Must** = needed for the Idea Fair. **Should** = add if time allows.

### Onboarding
| ID | Requirement | Priority |
|---|---|---|
| ON-1 | List Canvas, PrairieLearn, Gradescope and WebAssign with Connect buttons | Must |
| ON-2 | Connecting shows a simulated sync, then a connected state | Must |
| ON-3 | No username or password fields anywhere | Must |
| ON-4 | A Continue button opens the Unified Feed | Must |

### Unified Feed (home)
| ID | Requirement | Priority |
|---|---|---|
| UF-1 | Show work due today and this week, sorted by due time | Must |
| UF-2 | Each item shows title, course, platform and due date | Must |
| UF-3 | "Canvas only" / "Illini Hub" toggle shows 4 vs. 8 items due this week | Must |
| UF-4 | Items can be checked off | Must |
| UF-5 | Filter by platform | Should |

### Weekly View
| ID | Requirement | Priority |
|---|---|---|
| WV-1 | Seven-day strip with the items due each day | Must |
| WV-2 | Long-range timeline of midterms, finals and papers | Must |
| WV-3 | Tapping an item opens its details | Should |

### Assignments
| ID | Requirement | Priority |
|---|---|---|
| AS-1 | List all assignments with a link back to the source platform | Must |
| AS-2 | Links open a mock handoff message, not the real site | Must |
| AS-3 | Sort by due date or course | Should |

### Notifications
| ID | Requirement | Priority |
|---|---|---|
| NT-1 | Show alerts for upcoming deadlines and important dates | Must |
| NT-2 | Tapping an alert opens the related assignment | Should |

### AI extraction
| ID | Requirement | Priority |
|---|---|---|
| AI-1 | Show a sample course page from a platform with no API | Must |
| AI-2 | "Extract" produces title, course and due date, and adds the item to the feed | Must |
| AI-3 | Label the step as simulated | Must |

### Demo controls
| ID | Requirement | Priority |
|---|---|---|
| DC-1 | "Reset demo" restores the starting state | Must |

## 5. Non-functional requirements

- Single self-contained HTML file with no build step
- Works offline once the file is saved on the demo device
- Full screen on phones, shown in a phone frame on laptops
- Readable text contrast and tap targets of at least 44 px
- No console errors during the walkthrough

## 6. Design

- Dark navy background with an orange accent (proposed)
- Own wordmark and text labels, with no university or platform logos
- Footer: "Student concept demo. Not affiliated with UIUC or any listed platform."
- Bottom navigation: Feed, Week, Assignments, Alerts

## 7. Sample data

All invented. The demo's "today" is **Monday, December 7, 2026**.

### Due this week
| # | Course | Item | Platform | Due |
|---|---|---|---|---|
| 1 | MATH 241 | Homework 12 | Canvas | Mon Dec 7, 11:59 PM |
| 2 | PHYS 211 | Prelecture 24 | PrairieLearn | Tue Dec 8, 8:00 AM |
| 3 | RHET 105 | Draft peer review | Canvas | Tue Dec 8, 5:00 PM |
| 4 | CS 124 | Daily lesson | PrairieLearn | Wed Dec 9, 11:59 PM |
| 5 | MATH 241 | Online problem set | WebAssign | Thu Dec 10, 11:59 PM |
| 6 | PHYS 211 | Lab report | Gradescope | Fri Dec 11, 5:00 PM |
| 7 | CS 124 | Project checkpoint | Canvas | Fri Dec 11, 11:59 PM |
| 8 | RHET 105 | Final reflection | Canvas | Sun Dec 13, 11:59 PM |

### Long range
| Course | Item | Due |
|---|---|---|
| RHET 105 | Final paper | Mon Dec 14 |
| CS 124 | Final project | Tue Dec 15 |
| MATH 241 | Final exam | Wed Dec 16 |
| PHYS 211 | Final exam | Fri Dec 18 |

### AI extraction example
PHYS 211, "Bonus quiz", due Sat Dec 12, 11:59 PM, from a sample page with no API. Adding it raises the Illini Hub count from 8 to 9.

## 8. Booth walkthrough (about 60 seconds)

1. Onboarding: connect accounts
2. Feed in "Canvas only" mode
3. Switch to "Illini Hub"
4. Run the AI extraction
5. Show the finals timeline
6. Open one notification
7. Reset the demo

## 9. Acceptance checklist

- [ ] All "Must" requirements work
- [ ] Toggle shows 4 and 8 before extraction
- [ ] Walkthrough runs start to finish on a phone and a laptop
- [ ] Works with Wi-Fi off from the saved file
- [ ] Reset returns to onboarding with the original data

## 10. Other Idea Fair deliverables

- **Trifold:** problem, solution, target audience, competitive landscape, Ten Types of Innovation
- **Pitch:** opening show-of-hands question and the missed-assignments hook

## 11. Competitive landscape

| Tool | Gap, as described in our proposal |
|---|---|
| Illinois App | No connection to assignments or coursework; a possible partner |
| Coursicle, DormWay | Link with Canvas but not third-party apps such as PrairieLearn |

## 12. Open questions

- Is a website acceptable in place of the Figma demo listed in the proposal?
- When is the Idea Fair?
- Does the team have a logo or preferred colors?
- Have the competitor claims been checked against the current versions of those tools?
- What did stakeholder interviews (freshmen, sophomores, upperclassmen, instructors) show?
- How would the full app handle account permissions, student privacy and each platform's terms of use?
