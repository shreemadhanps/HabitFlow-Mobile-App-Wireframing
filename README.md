# HabitFlow – Mobile App Wireframing

Low-fidelity wireframes and a clickable prototype for **HabitFlow**, a habit and study tracker for college students. Designed in **Figma** using a design thinking process (Empathize → Define → Ideate → Prototype → Test).

| | |
|---|---|
| **Figma design file** | https://www.figma.com/design/C6Olh7Hx6efsAwPRj4qT1q/HabitFlow-%E2%80%93-Low-Fidelity-Wireframes |
| **Figma prototype** | https://www.figma.com/proto/C6Olh7Hx6efsAwPRj4qT1q/HabitFlow-%E2%80%93-Low-Fidelity-Wireframes?node-id=2-2&starting-point-node-id=2%3A2<br>(starts on *1 Welcome*) |
| **Project report** | [HabitFlow-Design-Thinking-Report.pdf](docs/HabitFlow-Design-Thinking-Report.pdf) |
| **Presentation** | [HabitFlow-Final-Presentation.pdf](docs/HabitFlow-Final-Presentation.pdf) |

![All 8 HabitFlow screens in Figma](screenshots/all-screens.png)

---

## Project overview

HabitFlow helps students check in on daily habits, study without the phone pulling them away, and see real progress. This project covers the early design stage: user research, personas, user flows, eight low-fidelity mobile screens and a clickable prototype. Everything is greyscale, so feedback stays on structure and flow rather than visuals.

## Problem statement

Students start study plans and habits with good intent but often drop them quickly. Existing apps tend to need too much setup, show little sense of progress, punish a single missed day and don't fit irregular college timetables.

*The "drop them quickly" claim and three of the five user needs below are assumptions that have not yet been validated with real students (see [Research](#research-and-validation-status)).*

## Objectives

- Do basic user research to define user needs
- Create two user personas and the core user flows
- Design low-fidelity wireframes for 8 mobile screens in Figma
- Connect the screens into a working clickable prototype
- Document the design thinking process

## Design thinking process

| Stage | What was done |
|---|---|
| **Empathize** | Competitor analysis of Habitica, Forest and Loop Habit Tracker; five sample user insights, each labelled with its basis and validation status |
| **Define** | Two personas (Priya, a focused achiever; Arjun, a busy juggler), problem statements and "How might we" questions |
| **Ideate** | Brainstorm, MoSCoW feature priorities, information architecture (4-tab navigation), 5 user flows |
| **Prototype** | 8 editable Figma frames built from reusable components; 31 prototype links; interactive toggles |
| **Test** | Click-through check of every screen and interaction in the Figma prototype; a usability test with students is planned as the next step |

### Research and validation status

| User need | Basis | Status |
|---|---|---|
| Quick setup | Competitor review (Habitica is reported as overwhelming to start) | Partly supported |
| Fewer distractions | Competitor review (Forest exists to keep people off other apps) | Partly supported |
| Visible progress | Assumption | Needs validation |
| Forgiveness for missed days | Assumption | Needs validation |
| Flexible schedules | Assumption | Needs validation |

The personas and insights are **sample data**, clearly labelled as assumptions in the report. They are not results from real participants.

### User flows

Five flows: onboarding, add a habit, complete a daily habit, focus timer and progress tracking.

![User flows: onboarding and daily tasks](assets/user-flow-overview.png)
![User flows: add a habit and complete a habit](assets/user-flow-add-and-complete-habit.png)

## Features

- **2-step onboarding** with goal templates and a skip option
- **Today dashboard** with one-tap check-ins, a progress ring and a streak
- **1 skip day per week**, so one missed day doesn't end a streak
- **Habits on chosen days**, for irregular timetables
- **Focus timer** with Do Not Disturb, linked to the study goal
- **Weekly progress** with study minutes per day and per-habit completion

## Screens

| 1 Welcome | 2 Pick goals | 3 Set reminder | 4 Today |
|---|---|---|---|
| ![Welcome](screenshots/01-welcome.png) | ![Pick goals](screenshots/02-pick-goals.png) | ![Set reminder](screenshots/03-set-reminder.png) | ![Today](screenshots/04-today.png) |

| 5 Add habit | 6 Focus setup | 7 Focus timer | 8 Progress |
|---|---|---|---|
| ![Add habit](screenshots/05-add-habit.png) | ![Focus setup](screenshots/06-focus-setup.png) | ![Focus timer](screenshots/07-focus-timer.png) | ![Progress](screenshots/08-progress.png) |

All screenshots are exported from the Figma file. Frame size is 360 × 800, set in Inter, greyscale only.

## Prototype interactions

![Figma prototype connections](screenshots/figma-prototype-connections.png)

| Screen | Interactions in the Figma prototype |
|---|---|
| 1 Welcome | Get started → Pick goals · I have an account → Today |
| 2 Pick goals | Goal cards toggle · Continue / Skip → Set reminder · Custom → Add habit · Back |
| 3 Set reminder | Day buttons toggle · Finish setup / Skip for now → Today · Back |
| 4 Today | Check circles tick and untick · + Add habit → Add habit · Start focus session → Focus setup · Bottom tabs |
| 5 Add habit | Day buttons and reminder switch toggle · Save habit / Close → Today |
| 6 Focus setup | Duration chips and Do Not Disturb switch toggle · Start focus session → Focus timer · Bottom tabs |
| 7 Focus timer | Pause ↔ Resume · End session → Progress · Down arrow → Focus setup |
| 8 Progress | Week arrows switch between this week and last week (frame *8b*) · Bottom tabs |

The prototype shows fixed content, so the timer always reads 18:42 and the numbers don't change.

## Figma file structure

- **0 Cover**: project summary
- **1 Welcome … 8 Progress**: the 8 screens, plus **8b Progress – last week** (a prototype state)
- **Components** section:
  - Button/Primary
  - Button/Secondary
  - Goal card (Off/On)
  - Day toggle (Off/On)
  - Switch (Off/On)
  - Check circle (Off/On)
  - Duration chip (Off/On)
  - Nav tab (Active Yes/No)
  - Pause button (Pause/Resume)

  Each two-state component switches between its states when clicked in the prototype.

## Key design decisions

| Decision | Reason |
|---|---|
| Goal templates in onboarding | Reduce setup effort |
| One-tap check circle (44 px+) | Logging should take seconds |
| Skip day, best streak kept | One miss shouldn't end a habit |
| Focus timer one tap from Today | Fewer chances to drift to other apps |
| Greyscale, real labels | Test structure and flow before visual design |

## Tools and technologies

- **Figma**: wireframes, components, interactive components and prototyping
- **Claude** (Anthropic): research write-up, report, presentation and the first reference wireframes
- **GitHub**: project portfolio

## Repository structure

```
HabitFlow-Mobile-App-Wireframing/
├── README.md
├── docs/
│   ├── HabitFlow-Design-Thinking-Report.pdf
│   ├── HabitFlow-Design-Thinking-Report.docx
│   ├── HabitFlow-Final-Presentation.pdf
│   └── HabitFlow-Final-Presentation.pptx
├── screenshots/
│   ├── 01-welcome.png … 08-progress.png
│   ├── all-screens.png
│   ├── figma-cover.png
│   └── figma-prototype-connections.png
└── assets/
    ├── user-flow-overview.png
    └── user-flow-add-and-complete-habit.png
```

## Next steps

- Run a short usability test with students using the Figma prototype
- Validate the three assumed user needs
- Move to mid-fidelity: type scale, spacing system and a component library

## Author

**Shree Madhan P S**  
III year, Computer Science and Business Systems  
V.S.B. Engineering College, Karur

[LinkedIn profile URL] · [Portfolio URL]
