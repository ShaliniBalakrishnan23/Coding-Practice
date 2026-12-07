
# Software Testing - Basics

## 1. Introduction to Software Testing
Software Testing is the process of verifying and validating a software application to ensure that it works as expected and meets the specified requirements.

- **QA (Quality Assurance):** Focuses on preventing defects by improving processes.
- **QC (Quality Control):** Focuses on checking product quality.
- **Testing:** Identifies defects in the software.

## 2. Types of Software Testing

### Functional Testing
Checks whether the application's features work according to the requirements.

Examples:
- Unit Testing
- Integration Testing
- System Testing
- Acceptance Testing
- Smoke Testing
- Sanity Testing
- Regression Testing

### Non-Functional Testing
Checks how well the application performs.

Examples:
- Performance Testing
- Load Testing
- Stress Testing
- Security Testing
- Usability Testing
- Compatibility Testing
- Reliability Testing

## 3. Manual Testing vs Automation Testing

- **Manual Testing:** Testers execute test cases manually without automation scripts.
- **Automation Testing:** Uses tools and scripts to execute test cases automatically.

Common tools: Selenium, PyTest, Postman and JMeter.

## 4. Levels of Software Testing

- **Unit Testing:** Tests individual functions or components.
- **Integration Testing:** Checks interaction between different modules.
- **System Testing:** Tests the complete application.
- **Acceptance Testing:** Verifies whether the application meets user and business requirements.

## 5. Important Testing Types

- **Smoke Testing:** Checks whether the basic functionalities of a new build work.
- **Sanity Testing:** Checks whether a specific change or bug fix works correctly.
- **Regression Testing:** Ensures that new code changes do not affect existing functionalities.

## 6. Important Testing Concepts

- **Test Case:** A set of steps, inputs and expected results used to verify a feature.
- **Test Scenario:** A high-level situation or functionality to be tested.
- **Bug/Defect:** An error that causes the application to behave incorrectly.
- **Expected Result:** The outcome that should occur.
- **Actual Result:** The outcome obtained during testing.
- **Severity:** How serious a defect is.
- **Priority:** How urgently a defect should be fixed.

## 7. Testing Approaches

- **Black Box Testing:** Tests functionality without knowing the internal code.
- **White Box Testing:** Tests internal code, logic and execution paths.
- **Gray Box Testing:** Tests functionality with partial knowledge of internal implementation.

## 8. Bug Life Cycle

The Bug Life Cycle describes the stages a defect goes through from identification to closure.

**New → Assigned → Open → Fixed → Retest → Verified → Closed**

If the issue still exists after fixing, the defect is reopened.

## 9. Software Testing Life Cycle (STLC)

STLC is a sequence of activities performed by the testing team to ensure software quality.

### Six Phases of STLC

1. **Requirement Analysis:** Understand requirements and identify what needs to be tested.
2. **Test Planning:** Decide testing strategy, resources, tools and schedule.
3. **Test Case Development:** Prepare test scenarios, test cases and test data.
4. **Test Environment Setup:** Configure the hardware, software and tools required for testing.
5. **Test Execution:** Execute test cases, compare actual and expected results, and report defects.
6. **Test Cycle Closure:** Prepare test reports, analyze results and document lessons learned.

### Requirement Traceability Matrix (RTM)
RTM maps software requirements to their corresponding test cases to ensure complete test coverage.

## 10. SDLC vs STLC

- **SDLC (Software Development Life Cycle):** Focuses on designing and developing software.
- **STLC (Software Testing Life Cycle):** Focuses on planning, executing and completing software testing activities.
