# Project Proposal: Step by Step (خطوة - خطوة)

**Team Name:** StepByStep  
**Product Owner:** Nada Nidal Al-Nakhalah (`220232678`)  
**Submission Date:** November 29, 2026  
**GitHub Repository:** `https://github.com/NadaNidal/step-by-step`

---

## 1. Project Overview
"Step by Step" is a lightweight Android task management app built for university students who feel overwhelmed by big assignments and daily study tasks. It lets users break large tasks into simple 10-minute steps, earn weekly points as they finish each step, and adjust reminder sound levels so they can study without distractions. The project is currently in the UI/UX design and planning phase, with initial screen mockups prepared before starting Java implementation in Android Studio.

## 2. Problem Statement
Many university students delay starting big assignments or exam study sessions because the workload feels too heavy all at once. Most basic to-do apps only provide plain checklists that treat a 3-hour project the same as a quick task, so students easily lose motivation during the week. In addition, standard phone alerts are either too loud in quiet study spaces like libraries or easily missed at home. "Step by Step" solves this by dividing large tasks into easy 10-minute steps, tracking weekly progress with points, and providing a dedicated volume control slider for reminders.

## 3. Target Users

**Primary User Type 1: University Student**
- **Description:** College students managing multiple courses, assignments, and exams every week.
- **Goals:** Break study topics into small daily steps, stay motivated with weekly points, and finish tasks on time.
- **Pain Points:** Procrastinating on big tasks, losing track of weekly progress, and getting distracted by loud alerts.

**Primary User Type 2: Self-Learner**
- **Description:** Students or beginners learning extra skills (such as programming or reading) in their free time.
- **Goals:** Build a consistent daily habit of spending 10–20 minutes on personal goals.
- **Pain Points:** Difficulty staying consistent every day when progress feels too slow.

**Secondary User Type 3: Study Partner (Optional)**
- **Description:** A classmate or study peer working on shared academic goals.
- **Goals:** Review weekly point milestones and stay accountable with peers.
- **Pain Points:** No simple way to track steady daily progress before deadlines.

## 4. Core Features (Must-Have for MVP)

1. **User Profile & Local Session**
   - **Description:** Sets up the student's personal workspace and saves preferences locally on the device.
   - **User Benefit:** Keeps the user's tasks, weekly points, and sound settings saved safely across sessions.

2. **Add Task & 10-Min Steps**
   - **Description:** Lets users create a new task with a title, notes, due date, and small 10-minute steps.
   - **User Benefit:** Makes big, stressful assignments feel simple and easy to start right away.

3. **Daily Task Checklist**
   - **Description:** Displays tasks on the home screen with interactive checkboxes and a live progress bar.
   - **User Benefit:** Gives a clear view of daily tasks and updates completion progress immediately.

4. **Weekly Points Log**
   - **Description:** Adds points automatically when steps are checked off and shows daily totals (Saturday–Friday).
   - **User Benefit:** Keeps students motivated by rewarding small daily efforts throughout the week.

5. **Alert Volume Control**
   - **Description:** A dedicated settings screen with a slider to set reminder sound volume from 0% to 100%.
   - **User Benefit:** Lets users adjust notification loudness based on their study environment (library vs. home).

6. **Edit & Delete Tasks**
   - **Description:** Allows users to update task details, change due dates, or remove finished tasks.
   - **User Benefit:** Helps users keep their task list clean and accurate when schedules change.

## 5. Additional Features (Nice-to-Have)
1. **10-Minute Countdown Timer** - A simple timer inside the task screen to help the user focus for 10 minutes on one step.
2. **Dark Mode Theme** - A dark color option for comfortable studying at night.
3. **Weekly Goal Badge** - A star badge shown when the user reaches their weekly points target.

## 6. Technical Stack

**Frontend / Mobile UI:**
- **Framework:** Android XML Layouts + Material Design
- **Styling:** Custom brand palette (`#0D9488`, `#1E293B`, `#F8FAFC`) matching initial UI mockups

**Backend / App Logic:**
- **Language:** Java (Android SDK)
- **Settings Storage:** SharedPreferences (for saving alert volume settings)

**Database:**
- **DBMS:** SQLite (`SQLiteOpenHelper`) for offline local storage of tasks, micro-steps, and weekly points

**Development Tools:**
- **Version Control:** Git / GitHub (`@NadaNidal`)
- **Project Management:** GitHub Projects
- **Testing:** JUnit / Espresso
- **CI/CD:** GitHub Actions (basic Gradle build checks)

## 7. System Architecture
The system is currently in the initial UI/UX design stage (wireframes and screen mockups are ready). During development, data flows locally on the Android device as follows:

`User → Android UI (XML Screens) → Java Activities & Logic → SQLite Database / SharedPreferences`

- **Android UI Layer (XML):** Displays the four designed screens: Home Checklist, Weekly Points Log, Alert Volume Control, and Add New Task Form.
- **Java Logic Layer:** Handles button clicks, checkbox updates, task validation, weekly points calculation, and audio/notification volume adjustments.
- **Database Layer (SQLite):** Stores relational tables (`Tasks` and `WeeklyPoints`), while `SharedPreferences` saves the user's volume slider setting.

## 8. Project Timeline
- **Sprint 1 (Week 3–4):** Finalize UI design mockups, set up Android Studio & GitHub repo, and create the SQLite `DatabaseHelper` schema.
- **Sprint 2 (Week 5–6):** Implement the Add Task screen (`AddTaskActivity`) and display saved tasks on the Home screen (`MainActivity`).
- **Sprint 3 (Week 7–8):** Implement interactive task checkboxes, live progress bar updates, and automatic weekly points calculation.
- **Sprint 4 (Week 9–10):** Build the Weekly Points Log screen (`WeeklyPointsActivity`) and Alert Volume Control screen (`VolumeSettingsActivity`).
- **Sprint 5 (Week 11–12):** Add Edit/Delete task features and nice-to-have items (10-minute countdown timer or Dark Mode) if time permits.
- **Sprint 6 (Week 13–14):** Final testing, bug fixes, documentation, and presentation prep.

## 9. Success Criteria
The project will be considered successful if:
- [x] All core features are implemented and working
- [x] Users can complete primary workflows without errors
- [x] Code is well-documented and maintainable
- [x] Test coverage is at least 70%
- [x] Application is responsive and user-friendly
- [x] Security best practices are followed
- [x] Users can break a task into steps, check them off, and see their weekly points update accurately in SQLite
- [x] The alert volume slider saves and restores the user's chosen volume percentage properly

## 10. Risks and Mitigation
- **Risk 1:** Limited time due to other university courses.
  - **Mitigation:** Keep the design simple, stick to the 6 core features first, and follow the 2-week sprint schedule.
- **Risk 2:** SQLite database query or UI refresh bugs.
  - **Mitigation:** Test `DatabaseHelper` CRUD methods early with unit tests before connecting all UI screens.
- **Risk 3:** Scope creep (adding extra features too early).
  - **Mitigation:** Freeze MVP requirements based on the current UI designs and defer extras strictly to Sprint 5.
- **Risk 4:** Not reaching 70% test coverage by the end.
  - **Mitigation:** Write JUnit tests for points calculation and task logic at the end of every sprint.

## 11. Team Roles and Responsibilities
- **Nada Nidal Al-Nakhalah - Product Owner (+ Lead Developer):**
  - Manages product backlog
  - Defines priorities and prepares UI designs
  - Accepts completed work and leads Java/XML implementation
- **[To be assigned] - Scrum Master:**
  - Facilitates Scrum ceremonies
  - Removes blockers
  - Tracks progress on GitHub Projects
- **[To be assigned] - Developer (UI & Testing):**
  - XML layout refinements and Espresso UI tests
- **[To be assigned] - Developer (Database & Logic):**
  - SQLite queries, Java logic, and JUnit tests

## 12. Deliverables
- Working Android application
- Source code on GitHub
- Documentation (`README.md`, `/docs/project-proposal.md`, `/docs/product-backlog.md`)
- Test suite (JUnit / Espresso)
- Presentation slides
- Demo video

**Approved by Team:**  
Nada Nidal Al-Nakhalah — November 29, 2026

**Instructor Approval:**  
Date: _______________
