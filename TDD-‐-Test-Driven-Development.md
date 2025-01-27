# Test Driven Development (TDD) Report for “Smart Class Routine Management System”

## `Author`: <a href="Akila-Page" style="text-decoration: none;">Akila Nipo</a>

---

# `📚 Introduction`

Test Driven Development (TDD) is a **software development methodology** where **test cases** are written before the actual code that fulfills them. It follows a **short, repetitive development cycle** to ensure correctness and precise design. 

  <p align="center">
    <img src="images/TDD/TDD-darkbg.png" alt="Failed Test Cases" width="35%"/>
  </p>

The main steps include:

➡️ 1. **Add a Test**: Write a test case based on function requirements.

➡️ 2. **Run Tests**: Confirm that the new test fails.

➡️ 3. **Write Code**: Develop the code required to pass the test.

➡️ 4. **Run Tests Again**: Ensure all tests pass.

➡️ 5. **Refactor Code**: Remove redundancy and optimize.

➡️ 6. **Repeat**: Continue the cycle to build up functionality.

🔁 _**TDD focuses on improving the design of code while ensuring that functionality is always tested through iteration.**_

---

## `📜 TDD vs. Unit Testing`

<p align="center">
  <img src="images/TDD/TDD.png" alt="Image 1" width="45%" style="display: inline-block; margin-right: 5%;" />
  <img src="images/TDD/unitTestingLifecycle.jpg" alt="Image 2" width="35%" style="display: inline-block;" />
</p>

| **Aspect**           | **TDD**                                                             | **Unit Testing**                                             |
|----------------------|---------------------------------------------------------------------|--------------------------------------------------------------|
| **Purpose**          | Drives design by ensuring **tests are in place before** coding          | Validates individual units of code after implementation      |
| **Development Cycle**| Test-first approach with **continuous refactoring**                    | Test-after approach with static test cases                    |
| **Code Reliability** | Ensures high reliability through **iterative testing**                   | Primarily confirms correctness without guiding design        |
| **Ideal Use Cases**  | Complex, evolving projects needing strong design alignment          | Smaller projects or specific features within larger projects |

---

### **⚡ Summary**

- **TDD**: Ideal for projects requiring robust code design and maintainability.
- **Unit Testing**: Suitable for simple validation tasks and focused testing of specific sections.

---

## 🔧 Pre-requisites

➡️ **Tools**: Visual Studio Code

➡️ **Framework**: Node.js with Express

➡️ **Unit Testing Tool**: Mocha (with Chai for assertions)

➡️ **Test Coverage Tool**: `npm install nyc --save-dev`

---

## `📋 Procedure`

1. **Setup Mocha**: Create a `test` folder and add the test file (e.g., `syllabusFilter.test.js`).

2. **Write Initial Test Cases**: Design tests to verify each function’s expected behavior.  
   *[Unit Testing Guide](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Unit-Testing-Tool-%E2%80%90-Mocha)*

3. **Run Initial Tests**: Execute Mocha tests:
   

     `mocha test/syllabusFilter.test.js`


4. **Implement Code**: Write code to meet failing test cases.

5. **Refactor and Repeat**: Optimize code to ensure efficiency.

---

## `🚨 Test Case Fails`

### Example Feature: **Filter Syllabus**

- **Initial Test Case Failure**  
- **Feature**: Filtering Syllabus  
- **Observation**: Out of **_8 test cases_**, **_all of them failed_** due to missing conditions for fetching syllabus.

  <p align="center">
    <img src="images/TDD/TDDfAILS.jpg" alt="Failed Test Cases" width="85%" />
  </p>

  ***At the time of failure, the function to filter syllabus was:***
  
  <p align="center">
    <img src="images/TDD/FUNDTIONwhenTDDfailed.jpg" alt="Failed Test Cases" width="55%"/>
  </p>

---

## `✅ Test Case Passes`

### **Resolution**

- **Completed Function Logic**: The logic for fetching the syllabus was implemented successfully, **_passing all tests_**.

  <p align="center">
    <img src="images/TDD/c1.jpg" alt="Failed Test Cases" width="55%"/>
  </p>
  <p align="center">
    <img src="images/TDD/c2.jpg" alt="Failed Test Cases" width="55%" />
  </p>

  <p align="center">
    <img src="images/TDD/c4.jpg" alt="Failed Test Cases" width="55%" />
  </p>
  <p align="center">
    <img src="images/TDD/c5.jpg" alt="Failed Test Cases" width="55%" />
  </p>
  <p align="center">
    <img src="images/TDD/c6.jpg" alt="Failed Test Cases" width="55%"/>
  </p>
  <p align="center">
    <img src="images/TDD/c7.jpg" alt="Failed Test Cases" width="55%"/>
  </p>



- **Verification**: We checked the function’s performance for the test case with the following command:
  

 **` mocha test/syllabusFilter.test.js`**


  <p align="center">
    <img src="images/TDD/testcommand.jpg" alt="Failed Test Cases"/>
  </p> 

  <p align="center">
    <img src="images/TDD/TDDpasses.jpg" alt="Failed Test Cases" width="85%" />
  </p> 

## `📊 Results`

### **Test Coverage Report**

To generate a test coverage report, run the following commands:

```bash
npm install nyc --save-dev
npx nyc report --reporter=text

```

<p align="center">
  <img src="images/TDD/testReportcommand.jpg" alt="Image 1"/>
</p>

## `📊 Report Analysis`

  <p align="center">
    <img src="images/TDD/testCoverageReport.jpg" alt="Failed Test Cases" width="75%"/>
  </p> 

 ✅ **Statement Coverage**: **_93.24%_** – Most lines are tested, with a few uncovered lines.
  
 ⚙️ **Branch Coverage**: **_75%_**  

 ✔️ **Function Coverage**: **_100%_** – All functions in the file are covered by tests.  

 📜 **Line Coverage**: **_100%_** – All lines of code are executed during tests, except for a few uncovered lines mentioned below.

---

#### 🔍 **Uncovered Lines**:
- Lines: 45, 62, 79, 106, 182

---

### 📈 **Total Coverage**: 93.24%

---

# **Test Suite Documentation: Smart Class Routine Management System**

🌟 [**Test Cases for Sprint-2**](https://github.com/JUCSE49-Mavericks/Smart-Class-Routine-Management-System/wiki/Sprint-2-%E2%80%90-(Test-Cases)) 