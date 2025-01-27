<p align="center"><img src="images/Sprints/Sprint2/sprint-retrospectives.png"></p> 


---


## 🗓 **Date, Time, and Platform**  
**15-Novermber-2024** | **10:30 PM** - **11:15 PM** | **Google Meet**  


---


## 📝 **Meeting Chair & Note Taker**  
`Akila Nipo (AN)`  


---


## 🔄Attendees  
`Sadia Hossain(SH)` `Umma Sumaiya Jahan(UJ)` `Tajrimin Mitu(TM)` `Trisha Sarkar(TS)`  `Rubayed All Islam(RAI)` 


---


## 📝 [Sprint 2 Evaluation Questions](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#-evaluation-and-analysis)
- **[What went well?](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#-evaluation-and-analysis)**

- **[What went wrong?](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#-evaluation-and-analysis)**

- **[How can we improve?](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#-evaluation-and-analysis)**

- **[Improvements from SPRINT-1](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#-evaluation-and-analysis)**

- **[What have we learnt?](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#%EF%B8%8F-what-have-we-learnt-)**

- **[Project Tools](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#%EF%B8%8F-project-tools)**

- **[Development Practices](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#%EF%B8%8F-development-practices)**

- **[Timely Conduct of Meetings](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#%EF%B8%8F-timely-conduct-of-meetings)**

- **[Time Tracking Using TOOGL](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-Retrospective-Meeting-Minutes#%EF%B8%8F-time-tracking-using-toogl)**

- **[TDD](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/TDD-%E2%80%90-Test-Driven-Development)**


---

## 📊 [Evaluation and Analysis](#evaluation-analysis)



| **WHAT WENT WELL** | **WHAT WENT WRONG** | **HOW TO IMPROVE** | **IMPROVEMENTS FROM <br> SPRINT-1**  |
|---------------------|---------------------|---------------------|--------------------------------------|
| <br><br>**1) Schedule Class (Cancel, Confirm, Reschedule):**<br><br> ✅**The implementation of the Schedule Class feature** was successfully completed according to the test cases defined for *Test-Driven Development (TDD)*.<br><br> ✅**The models, controllers, and views** were implemented with thorough documentation, adhering to coding standards.<br><br> ✅Additionally, the **Continuous Integration (CI)** pipeline was successfully set up using a `ci.yml` file. | ⚠️Test cases encountered *timeout errors* when run on GitHub Actions.<br><br> ⚠️The issue stemmed from GitHub Actions attempting to access **MySQL** during continuous integration, which caused the tests to fail. | 🔄The test files need to be revised and optimized to prevent issues during **continuous integration (CI)**, ensuring that **MySQL** access does not cause timeouts or failures. | **Early Bug Detection:** <br><br> ✔ With **TDD**, writing tests before implementation helps in _**catching bugs early**_ in the development cycle, which _reduces the cost of fixing defects_.<br><br> ✔ In BDD, since tests are focused on user stories, some bugs related to implementation details might only surface during later stages of testing or deployment. | 
|<br><br> |<br><br> |<br><br> |<br><br> |
| <br><br>**2) Approve Rescheduling Request:**<br><br> ✅Implementation completed successfully with **proper UI**, documentation, and coding standards.<br><br>  ✅The **CI pipeline** was successfully established using a `ci.yml` file. | ⚠️Test cases showed *errors* while doing CI/CD on GitHub Actions. | 🔄Update test cases, review logs, fix the issues, and rerun the process to ensure *stability*. |✔**TDD** (Test-Driven Development) ensured that code is developed with a _focus on passing tests before functionality_, leading to **more reliable and bug-free implementations**. |
|<br><br> |<br><br> |<br><br> |<br><br> |
| <br><br>**3) Filter Syllabus:**<br><br> ✅Successfully implemented the **Filter Syllabus** feature, including a well-designed UI and an additional syllabus download option.<br><br> ✅Handled **database queries** effectively with **smooth backend logic**.<br><br> ✅Followed **_Test-Driven Development (TDD)_** with all test cases passing successfully.<br><br> ✅Set up a **CI pipeline** in `ci.yml` file using GitHub Actions, which ran smoothly and **_successfully_** deployed the feature.<br><br> ✅Followed **coding standards** and documented the code thoroughly. | ⚠️A few minor *UI adjustments* were needed after the initial implementation. | 🔄Ensure **UI designs** are fully finalized before development to minimize post-development adjustments.<br><br> 🔄Expand **test coverage** by adding more test cases to handle *large datasets*. | ✔ **TDD** approach ensured _logic met requirements before implementation_.<br><br> ✔ Refactored logic into smaller, reusable components, ensuring **all test cases passed successfully**. <br><br> ✔ Increased **accuracy in code logic** by _refactoring with TDD_ <br><br> ✔ Achieved higher test coverage (**93%**). <br>[_CHECK Test Report_](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/TDD-%E2%80%90-Test-Driven-Development#-report-analysis) |
|<br><br> |<br><br> |<br><br> |<br><br> |
| <br><br>**4) View Academic Calendar:**<br><br> ✅Feature implementation completed successfully with proper documentation, adhering to **coding standards**.<br><br> ✅The **CI pipeline** was successfully established using a `ci.yml` file. | ⚠️Test cases showed *timeout errors* when run on GitHub Actions. | 🔄 Update test files to ensure the necessary code statements exist to resolve *timeout errors*. |✔ By using **TDD**, the source code was generated in a way that ensures the **correctness of each individual function**, <br><br>while in **BDD**, that wasn't completely possible, resulting in **some test cases not passing**. |
|<br><br> |<br><br> |<br><br> |<br><br> |
| <br><br>**5) Generate Makeup Class Routine:**<br><br> ✅**Documentation** and **coding standards** were maintained properly.<br><br> ✅Routine was generated according to *preferred time, day, room, and class needs* for a particular course.<br><br> ✅The **CI pipeline** was successfully established using a `ci.yml` file.<br><br> ✅Added more **test cases**, which passed successfully. | ⚠️**UI** could not generate the routine format as expected. | 🔄Update the **UI code**.<br><br> 🔄Add more **test cases** to the CI pipeline for handling *large datasets*. |✔ By using **TDD** - <br><br>✔ Code _quality and maintainability_ is improved.<br><br>✔Enabled _faster iterations and improved logic_.<br><br>✔Involves writing tests before implementation, allowing quickly **verify correctness after each change <br>which are difficult in  BDD** (implementing coding then testing) and also _some test cases are failed in sprint 1_. |
|<br><br> |<br><br> |<br><br> |<br><br> |
| <br><br>**6) Update Class Representative Information:**<br><br> ✅The implementation was successfully completed following the test cases defined using *TDD*.<br><br> ✅The **models, controllers, and views** were implemented with comprehensive documentation, adhering to **coding standards**.<br><br> ✅The **Continuous Integration (CI)** pipeline was set up successfully using a `ci.yml` file. | ⚠️Test cases failed when executed with **Mocha**, resulting in errors during the CI process on GitHub Actions. | 🔄Review and optimize test files, **models**, and **controller functions** to ensure test cases pass successfully, avoiding issues during CI and improving *reliability*. |✔Facilitates Continuous Integration (CI)<br><br>✔ _TDD are usually faster to execute_ , making it **easier to integrate them into a CI pipeline**. <br><br>✔**BDD** scenarios, being broader and more complex, may take _longer to run_, potentially _slowing down the CI process_, especially if a large number of scenarios are involved. | 
|<br><br> |<br><br> |<br><br> |<br><br> |
---

## [➡️ What have we learnt ?](#what-have-we-learnt)

### [➡️ Project Tools](#project-tools)

| **Tool**                                           | **Details**                                                                                                                                                                                                                                                                                        |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  **Trello**                                        | <br> ✅  Managed tasks, prioritized work, and tracked progress **visually**.<br><br>✅  Improved team organization, offering a **shared view** of task statuses and deadlines. <br><br>                                                                                                               |
| <br> | <br> |
|  **Discord**                                       | <br> ✅  Enabled **real-time communication**, making it easy to discuss and resolve issues instantly.<br><br>✅  Facilitated **quick updates** and announcements, keeping the team in sync.<br><br>                                                                                                    |
| <br> | <br> |
|  **Toggl**                                         | <br>✅  Used for **time-tracking** to log work hours and manage productivity.<br><br>✅  Allowed for monitoring **time spent** on tasks, promoting efficient **time management**. <br><br>                                                                                                            |
| <br> | <br> |
|  **GitHub**                                        | <br> ✅  Served as the primary platform for **version control**, **code collaboration**, and **code review**.<br><br>✅  Centralized all coding activities, ensuring every team member had access to the **latest code**. <br><br>                                                                    |
| <br> | <br> |
|  **Git Bash**                                      | <br> ✅  Supported smooth **command-line operations**, streamlining code management tasks.<br><br>✅  Simplified **branching**, **merging**, and other **Git processes**. <br><br>                                                                                                                  |
| <br> | <br> |
|  **Jira**                                          | <br> ✅  Used **_Jira_** for **issue tracking**.<br><br>                                                   |
| <br> | <br> |

---

### [➡️ Development Practices](#development-practices)

| **Practice**                                      | **Details**                                                                                                                                                                                                                                                                                        |
|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  **Test-Driven Development (TDD)**               | <br> ✅ Followed **TDD** practices by writing tests before implementing functionality.<br><br>✅ Improved code quality and ensured modular design, reducing bugs and enhancing maintainability.<br><br>                                                                             |
|  **Continuous Integration (CI) with GitHub Actions** | <br> ✅ Implemented **GitHub Actions** for CI/CD workflows, automating tests and builds on each code push.<br><br>                                                                                                                                        |
|  **Documentation Generation**                    | <br> ✅ Used **JSDoc** for automated documentation, making the codebase more accessible. <br><br>                                                                                                                                                                          |
|  **Followed Coding Standards**                   | <br> ✅ The team followed coding standards strictly, ensuring consistent formatting, naming conventions, and code structure across the entire codebase.<br><br>✅ **Improved Readability and Maintainability**: Standards improved readability, easing onboarding and code maintenance. |<br><br>
|  **Collaborative Coding**                        | <br> ✅ Used **GitHub** for version control, branching, and team-based code review.<br><br>✅ Used **Git Bash** for seamless CLI interactions with GitHub, streamlining code pushes, merges, and pulls.    <br><br>                                                                                             |

---
## [➡️ Timely Conduct of Meetings](#timely-conduct-of-meetings)

| **Practice**               | **Details**                                                                                                                                                                               |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Regular Meetings**        | <br> ✅ Held consistent **team meetings** to review progress, discuss challenges, and set priorities.<br><br>✅ Meetings provided a platform for **feedback**, updates, and realignment of **project goals**.                                                                                                                                       |
| **Coordination and Accountability** | <br> ✅ Promoted **responsibility** and awareness, with each member understanding their **role** and contributions.<br><br>✅ Fostered a culture of **accountability**, ensuring all tasks and deadlines were clear and adhered to.                                                                                                    |

---

## [➡️ Time Tracking Using TOOGL](#time-tracking-using-toggl)

<p align="center"><img src="images/Sprints/Sprint2/timeTracking1.jpg"></p> 
<p align="center"><img src="images/Sprints/Sprint2/timeTracking2.jpg"></p> 

### Conclusion

Sprint 2 has been successfully completed with significant progress in both **development practices** and **tool integrations**. We followed **Test-Driven Development (TDD)**, ensuring high **code quality** and maintainability. The implementation of **Continuous Integration (CI)** with **GitHub Actions** automated the testing and build process, improving efficiency. We also adhered to **coding standards** strictly, maintaining **consistent code formatting**, **naming conventions**, and **modular design**.

In terms of **project tools**, we used **Trello** for **task management**, **Discord** for **real-time communication**, and **Toggl** for **time-tracking**. **GitHub** facilitated version control and collaboration, while **Jira** was employed for **issue tracking**, helping us to stay on top of tasks and progress.

Overall, Sprint 2 was productive, with smooth collaboration, setting a solid foundation for further sprint cycles.