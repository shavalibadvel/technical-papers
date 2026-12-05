# Automation FrameWork

What is framework?
A framework is set of rules,files and reusable code for writing and maintaining tests.

Selenium is a WebDriver only controls the browser. The framework adds everything around it.

It is used mainly for regression,smoke and cross-bowsing testing of web-applications that often change.

## FrameWork Architecture
Architecture is how the framework is divided in layers, each with one job. a change in screen only effect one part of the code.

1.                        Test Classes
                (what to verify:login,cart,products)
                                |
2.                        Page Objects
                      (Locators and Actions)
                                |
3.                    Base and Utility Classes
                (Browser setups,waits,common actions)
                                |
4.                       Selenium WebDriver
                    (sends commands to browser)
                                |
5.                            Browser
                (Runs the application under  test)      

## Page Object Model (POM):
 Each screen gets its own class holding its locators and actions. If the login button changes, you update only the login page class. Page Factory is an optional way to declare those elements.

## Base classes
A base class is a parent class that holds code many other classes need. Child classes inherit it instead of rewriting it.  

- **BaseTest**: opens the browser before a test and closes it afterwards. All test classes extend it.
- **BasePage**: holds the driver, waits and common actions such as click and type. All page classes extend it.
- **Driver factory**: a helper, often used by BaseTest, that creates Chrome, Firefox or Edge as requested.
- **ThreadLocal driver**: gives each parallel test its own browser, so tests do not interfere.


## Reusable utilities
Utilities are helper methods written once and called from anywhere in the framework. They reduce duplicate code and make fixes easier.

*Base class vs utility*: a base class is inherited. A utility is simply called.

## Test data management
Test data management separates the inputs from the test steps. One test can then run many times with different values.

*Where it is used*: a login test runs with a valid user, a wrong password and a blank username. This approach is called data-driven testing.

## Logging
Logging records what the tests did, step by step, while they ran. It is the first place to look when something fails. Log4j2 is a common choice, often used through SLF4J.

- Logger: writes the message.
- Appender: decides where it goes, such as console or file.
- Layout: decides how each line looks.

## Reporting
Reporting summarises the results of a run in a form people can read quickly.
- A report shows: passed, failed and skipped tests, duration, error details, screenshots and environment.
- Built in: TestNG reports and Maven Surefire reports.
- Richer options: Extent Reports and Allure.
- How it connects: TestNG listeners send each test's result to the report.
*Where it is used*: testers analyse failures, and leads or managers check whether a build is ready to release.

## Screenshot on failure
The framework captures the browser screen automatically when a test fails, as evidence of what the user would have seen.

- Selenium feature: the TakesScreenshot interface and its getScreenshotAs method.
- Trigger: onTestFailure in a TestNG ITestListener, or an @AfterMethod that checks the result.
- Timing: capture before the browser closes.
- File name: include the test name and time, so files are not overwritten.
- Element screenshot: Selenium 4 can also capture a single element.

Where it is used: attached to reports and defect tickets. It helps show whether the cause was an error page, a pop-up or a missing button.

## Maven integration
Maven is a build tool that downloads libraries, compiles the code and runs the tests in a standard way.

- pom.xml: the file listing project details, dependencies and plugins.
- Dependencies: libraries such as Selenium and TestNG, downloaded automatically.
- Repositories: Maven fetches from a remote repository and caches in a local one.
- Standard folders: src/main/java for framework code, src/test/java for tests. Test-only projects often keep everything in the test folder.
- Lifecycle: validate, compile, test, package, verify, install, deploy. Running one phase runs the earlier ones first.
- Surefire plugin: runs tests in the test phase and can use testng.xml.
- Profiles: switch settings, for example smoke or regression suites.

*Where it is used*: mvn clean test runs the same way on your laptop and on a build server.                 

## Git integration
Git is a version control system that tracks every change to the code and lets a team work on it together. GitHub, GitLab and Bitbucket host Git repositories online.

## CI/CD fundamentals
CI/CD automates building, testing and releasing software, so problems are found soon after a change.
- Continuous Integration: developers merge often, and each change is built and tested automatically.
- Continuous Delivery: every passing build is ready to release, usually with manual approval for production.
- Continuous Deployment: every passing build goes to production automatically.
