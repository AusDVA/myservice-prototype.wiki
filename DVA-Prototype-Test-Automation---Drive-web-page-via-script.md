This documentation describes a process to automatically interact with the prototype at http://localhost:5000/ or http://myservice-disco.herokuapp.com/ or wherever.  This can be done to perform automated testing, or simply during development to reach certain states.  

For example, to start a claim, fill in details and click buttons to progress through screens.  

Automated testing enables regression testing to show that any changes that have been made have not affected any existing functionality.  However in saying this, we need to keep in mind that the prototype is not specifically intended to have any functionality.  We need to consider the value of automated testing in the prototype.

However the tools and tricks that are described here apply to create true functional testing of the real application for example in Dev or Test.

This tool and techniques are useful to developers as often we need to get the prototype in some state (for example select a claim and fill in some details).  

The tool that has been selected for this is the [Katalon Automation Recorder](https://www.katalon.com/resources-center/blog/katalon-automation-recorder/#), which is based on the Selenium IDE (however it hasn’t been updated since Firefox 55).

A decent tutorial I have found for it is from DZone - https://dzone.com/articles/execute-automation-testing-in-3-steps.


The test scripts are saved in the myservice-prototype/test-scripts directory of the prototype at https://github.com/AusDVA/myservice-prototype.
Simply open your web browser of choice (Firefox or Chrome are the only choices I believe) and install the Katalon Recorder extension.
Press the Katalon button on the browsers tool bar and its window should open.
Next press the Test Suites Open button (the folder) and navigate to the test-scripts directory.  Open the appropriate test script and hit play.  This will exercise the UI and get the application in to some state described in the test script.
