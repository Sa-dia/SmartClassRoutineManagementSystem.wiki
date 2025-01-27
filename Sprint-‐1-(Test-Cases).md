# Smart Class Routine Management System - Test Cases

## Feature: Generating Routine

---

### Test Case 1: Dynamic Time Slot Generation

| **Test ID**            | 1.1 |
|------------------------|------|
| **Test Designed By**   | Akila Nipo |
| **Testing Objective**  | Functional testing to generate time slots dynamically |
| **Test Input**         | Department: Computer Science & Engineering<br>Slot Count: 5<br>Slot Duration: 80<br>Start Time: 09:00<br>End Time: 17:00<br>Lunch Duration: 60 minutes<br>Lunch Time: 13:00 |
| **Expected Result**    | Slot Number: 1, Start Time: 09:00, End Time: 10:20, Duration: 80<br>Slot Number: 2, Start Time: 10:20, End Time: 11:40, Duration: 80<br>Slot Number: 3, Start Time: 11:40, End Time: 13:00, Duration: 80<br>Slot Number: 4, Start Time: 14:00, End Time: 15:20, Duration: 80<br>Slot Number: 5, Start Time: 15:20, End Time: 16:40, Duration: 80<br><br>**Lunch Break:** Duration: 60, Start Time: 13:00, End Time: 14:00 |
| **Actual Result**      | Slot Number: 1, Start Time: 09:00, End Time: 10:20, Duration: 80<br>Slot Number: 2, Start Time: 10:20, End Time: 11:40, Duration: 80<br>Slot Number: 3, Start Time: 11:40, End Time: 13:00, Duration: 80<br>Slot Number: 4, Start Time: 14:00, End Time: 15:20, Duration: 80<br>Slot Number: 5, Start Time: 15:20, End Time: 16:40, Duration: 80<br><br>**Lunch Break:** Duration: 60, Start Time: 13:00, End Time: 14:00 |

---

### Test Case 2: Course Distribution per Weekly Requirements

| **Test ID**            | 1.2 |
|------------------------|------|
| **Test Designed By**   | Akila Nipo |
| **Testing Objective**  | Functional testing to check course distribution per weekly counts, consecutive slots, and room requirements |
| **Test Input**         | Course Title: Software Engineering & ISD Lab<br>Teacher’s Name: Dr. Md. Musfique Anwar<br>Class: 4-1<br>Day: Thursday<br>Classes Per Week: 1<br>Slots Required: 2 |
| **Expected Result**    | Generated routine<br><br>Course Title: Software Engineering & ISD Lab<br>Teacher’s Name: Dr. Md. Musfique Anwar<br>Class: 4-1<br>Day: Thursday<br>Time: Start Time: 09:00, End Time: 10:00<br>Room: 203<br><br>Course Title: Software Engineering & ISD Lab<br>Teacher’s Name: Dr. Md. Musfique Anwar<br>Class: 4-1<br>Day: Thursday<br>Time: Start Time: 10:00, End Time: 11:00<br>Room: 203 |
| **Actual Result**      | Generated routine<br><br>Course Title: Software Engineering & ISD Lab<br>Teacher’s Name: Dr. Md. Musfique Anwar<br>Class: 4-1<br>Day: Thursday<br>Time: Start Time: 09:00, End Time: 10:00<br>Room: 203<br><br>Course Title: Software Engineering & ISD Lab<br>Teacher’s Name: Dr. Md. Musfique Anwar<br>Class: 4-1<br>Day: Thursday<br>Time: Start Time: 10:00, End Time: 11:00<br>Room: 203 |

---

### Test Case 3: Ensuring No Double Booking for a Teacher

| **Test ID**            | 1.3 |
|------------------------|------|
| **Test Designed By**   | Akila Nipo |
| **Testing Objective**  | Functional testing to ensure no double booking for the same teacher across different classes |
| **Test Input**         | Teacher’s Name: Dr. Md. Musfique Anwar<br>Preferred Time 1: Start - 09:00, End - 10:00<br><br>Assigned Courses:<br>- Course Title: Software Engineering & ISD Lab, Classes Per Week: 1, Slots: 1, Room type: Lab, Class: 4-1<br>- Course Title: OOAD, Classes Per Week: 1, Slots: 1, Room type: Lab, Class: 3-1 |
| **Expected Result**    | Generated routine<br><br>Course Title: Software Engineering & ISD Lab<br>Teacher’s Name: Dr. Md. Musfique Anwar<br>Class: 4-1<br>Day: Sunday<br>Time: Start Time: 09:00, End Time: 10:00<br>Room: 203 |
| **Actual Result**      | Generated routine<br><br>Course Title: Software Engineering & ISD Lab<br>Teacher’s Name: Dr. Md. Musfique Anwar<br>Class: 4-1<br>Day: Sunday<br>Time: Start Time: 09:00, End Time: 10:00<br>Room: 203 |

---

### Test Case 4: Assigned Course Teacher Test Cases
| **Description**                           | **Request Body**                                       | **DB Responses**                                 | **Expected Status** | **Expected Message**                              |
|-------------------------------------------|--------------------------------------------------------|-------------------------------------------------|---------------------|--------------------------------------------------|
| Update teacher for an existing course     | `{ "assigned_course_teacher_id": 1, "teacher_id": 2 }` | `[{"assigned_course_teacher_id": 1}], { "affectedRows": 1 }` | 200                 | "Teacher updated for existing course"             |
| Insert new course-teacher assignment      | `{ "assigned_course_teacher_id": 1, "teacher_id": 3 }` | `[], { "affectedRows": 1 }`                     | 200                 | "New course-teacher assignment added"            |
| Should return 500 on database error       | `{ "assigned_course_teacher_id": 1, "teacher_id": 2 }` | `null`                                          | 500                 | "Database error while assigning course to teacher"|

---

Each test case ensures that the system meets the functional requirements and provides a structured approach to validate routine generation, course distribution, and slot management.
