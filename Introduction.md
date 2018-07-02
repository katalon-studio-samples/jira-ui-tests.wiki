The JIRA UI Tests is a testing project with examples of performing UI functional automation test on JIRA Web Application using Katalon Studio. The examples in this project are various from simple to advance tests

## UI functional test introduction
**Functional testing** is a quality assurance (QA) process and a type of black-box testing that bases its test cases on the specifications of the software component under test. Functions are tested by feeding them input and examining the output. Functional testing usually describes what the system does.

**Functional UI testing** is basically testing any application’s User Interface determining how the application and the end users interact with each other. This generally includes testing how the application displays text, images, buttons, menus, icons and different controls.

## Test object definition
### Object Repository
* Object Repository is a place where all the Web elements are stored with different type of locators. In Katalon Studio, a Web element is also called as a test object.
* Test objects at Object Repository are grouped by a folder system for better management.
* Test objects can be created manually, or by the Web Recorder tool.
### Test Cases
* Test Cases is where all the test scenarios are located and grouped by a folder system. Each test case contains a few test steps demonstrating a test scenario. 
* Test cases can be created manually, or by the Web Recorder tool
* A test case can be executed individually with specified execution profile.
### Test Suites
* Test Suites is where all Test suites are stored. A Test suite is a collection of Test cases verifying a specific target.
* Test case at Test suite level can be executed with data-driven approach.
* Test report is also generated at Test suite level
### Test Suite Collection
* Test Suite Collection is a collection of Test Suites verifying a larger target.
* Test Suite at Test Suite Collection level has specific Test environment specified.
