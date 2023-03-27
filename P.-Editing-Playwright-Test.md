# A. Why Do We Need Playwright Test in Development?

Playwright test is an essential tool in development because it helps ensure the quality, reliability, and performance of web applications. Here are some reasons why Playwright test is important in development:

## 1. Automated browser testing

Playwright enables developers to write automated browser tests using a single API for multiple browsers, including Chrome, Firefox, and Safari. This helps ensure that the application works correctly across different platforms and devices.

## 2. Improved code quality

Automated tests written with Playwright help verify that the application functions as expected. By catching issues early in the development process, developers can improve code quality and minimize the chances of introducing bugs.

## 3. Reduced manual testing efforts

Manual testing can be time-consuming and error-prone. Playwright test automates repetitive tasks, enabling developers to focus on more complex issues and features.

## 4. Faster development cycles

By automating tests, developers can quickly verify that their changes haven't introduced new bugs or regressions. This speeds up the development process and allows for faster iteration on features and improvements.

## 5. Continuous Integration (CI) and Continuous Deployment (CD) support

Playwright test can be integrated with CI/CD pipelines, ensuring that tests are run automatically on each code change. This helps maintain high-quality code and reduces the risk of shipping faulty features to users.

## 6. Enhanced debugging capabilities

Playwright test provides features like automatic screenshots, network request/response logs, and video recording of test runs. These features make it easier to identify and debug issues during development.

## 7. Support for modern web technologies

Playwright test supports a wide range of web technologies, including Single Page Applications (SPAs), Progressive Web Apps (PWAs), and websites that rely on JavaScript frameworks like React, Angular, or Vue. This ensures that your tests remain relevant as your application evolves.

In summary, Playwright test is an important tool for modern web development because it helps developers ensure the quality and reliability of their applications, streamline the development process, and integrate with CI/CD pipelines for continuous testing and deployment.

# B. Positive Testing in Software Testing

In software testing, a **positive test** is a test that verifies that a system or application behaves correctly when it receives expected or valid input. The purpose of positive testing is to ensure that the system works as intended and meets the functional requirements.

## Positive Testing in Web Development

In the context of web development, positive testing could involve testing scenarios where a user:

- Enters valid data into a form
- Clicks on a working link
- Accesses a page that they have permission to view

Positive testing can help ensure that the application or website functions correctly in expected situations, and that users can complete their tasks without encountering errors or issues.

## Importance of Positive Testing

Overall, positive testing is an important part of software testing that complements **negative testing**, which focuses on identifying defects or vulnerabilities in the system that could lead to errors or security issues. Together, positive and negative testing can help ensure that the system is reliable, secure, and meets the user's needs.

# C. Negative Testing in Software Testing

Negative testing is a crucial aspect of software testing that focuses on verifying how a system or application behaves when it receives unexpected, invalid, or incorrect input. The primary goal of negative testing is to identify potential defects, vulnerabilities, or issues that could lead to errors or security problems.

## Negative Testing in Web Development

In the context of web development, negative testing might involve testing scenarios where a user:

- Enters invalid data into a form
- Attempts to access a non-existent or restricted page
- Interacts with broken or incorrect UI elements

Negative testing helps ensure that the application or website handles errors gracefully, displays appropriate error messages, and prevents users from performing unintended actions or exploiting vulnerabilities.

## Importance of Negative Testing

Negative testing plays a vital role in software testing, as it complements **positive testing**, which focuses on confirming that the system works correctly with valid input. By performing both positive and negative testing, developers and testers can:

- Increase the reliability and stability of the system
- Enhance the overall user experience by handling edge cases and errors
- Improve the security of the application or website by identifying and fixing vulnerabilities

In summary, negative testing is an essential part of software testing that helps ensure the system's robustness, security, and ability to meet users' needs in various scenarios.

# D. Playwright Installation and Test Recording Guide

This guide provides step-by-step instructions on how to install Playwright into your Visual Studio Code (VSCode) project and use the "record test" feature to create your own Playwright test.

## 1. Install Node.js

Playwright requires Node.js to be installed on your system. Visit [https://nodejs.org/](https://nodejs.org/) and download the latest LTS (Long Term Support) version. Install Node.js following the instructions for your operating system.

## 2. Download Virtual Studio Code (VSCode)

Download and launch the latest [VSCode] (https://code.visualstudio.com/download)

## 3. Install "Playwright Test for VsCode by Microsoft" Plugin

Go to Extension, install “Playwright Test for VsCode by Microsoft” in VSCode marketplace

## 4. Install Playwright Test commands

Install Playwright and its dependencies using the following command:

```
npm init playwright@latest --yes -- --quiet --browser=chromium --browser=firefox --browser=webkit --gha
```

## 5. Install the Playwright Test runner

Playwright Test is the recommended test runner for Playwright. Install it using the following command:

```
npm install --save-dev @playwright/test
```
## 6. Copy your project link

Locate the link of MyWebClass.org development link and copy the webpage address (https://chunlohk.github.io/mywebclass-simulation/) 

## 7. Copy Start the Test Recorder

Click on the Playwright Test Recorder icon in the VSCode sidebar or press `Ctrl+Shift+P` and search for "Playwright: Launch Test Recorder." Select the command and press Enter.

## 8. Record your test

In the Test Recorder, click the "Recording New" button. This will launch a new chromium browser instance. Paste the link you wish to test. Perform the actions you want to test on your website, and the recorder will generate the corresponding Playwright code.

## 9. Save the recorded test

Once you've finished recording your test, click the "cancel" button to stop record. The recorder will generate a test file with the recorded code. Save the file to your "tests" folder as test-[number of instace].spec.ts.

<img width="343" alt="image" src="https://user-images.githubusercontent.com/123031431/228068865-7cc87059-758a-4e53-9b18-67149e06e74f.png">


## 10. Run your test

To run your test, open the terminal or command prompt in your project folder (/tests) and run the following command:

```
npx playwright test
```
The test runner will execute your tests and display the results.