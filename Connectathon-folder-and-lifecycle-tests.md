The Document Registry Folder and Lifecycle Connectathon tests have been updated to use the new Conformance tool. This page describes how to run and evaluate those tests.

The Conformance Tests tool is part of XDS Toolkit which is available on the Connectathon network [here](https://cat-nist-tools.ihe-europe.net:8099/xdstools/). 

Background on the Conformance Tests tool is available [here](Conformance Test Tool).

## Testing procedure

The procedure for running of these two test suites is identical. All of the work is done in the Conformance Test tool

Within XDS Toolkit launch the Conformance Tests tool...

### Choose a Test Session and select your Registry

1. In the upper right corner is a light blue box labeled _Test Context_.   Click to open.
2. In the top section you can choose a Test Session.  Create/choose a Test Session named for your company. This will be your private work area.
4. In the bottom section you can choose the system holding your Document Registry configuration.
5. Press _Assign System for Test Session_ to confirm your settings.
6. Press the big X in the upper left corner to exit back to the Conformance Test tool.

### Initialize the test environment

1. Select the _Document Registry_ actor tab.
2. Select the _CAT Folder_ or _CAT Lifecycle_ option tab.
3. With your focus on the _Testing Environment_ section at the top of the page, if this is your first time running this tool against this Registry (using this Test Session) then select the _Reset_ box and then press _Initialize Testing Environment_.  This will initialize your Registry with Patient IDs and test data needed for testing. All the test bars under _Supporting Environment Configuration_ should be green. The Patient IDs submitted to your Registry will be listed following the test bars.

### Running the tests

1. You can run then all together by pressing the arrow in a circle icon in the bar labeled _Document Registry - CAT Folder Tests_ or by using the run button on each individual test.
2. The color coding of the test bars indicates test status: white for not run, green for success, and red for error.

### Logging your results in Gazelle

1. Looking back to the start of the procedure when you created your _Test Context_, you declared a _Test Session_ name using your company name. Log this name in the Gazelle chat window:

    Test Context - [Your Test Context Name]

2. DO NOT DELETE YOUR TEST RESULTS. The monitor that signs off on this test will review your results in the tool.

## Monitors - how to grade this test

1. Find the _Test Session_ name in the Gazelle chat.
2. Launch the Conformance Tests tool 
3. Open the _Test Context_ box in the upper right corner of the tool.
4. Select the _Test Session_ you found in chat.
5. Verify that the _System under test for this Test Session_ (bottom of the box) references the vendor's system.  If not discuss this with the vendor.
6. Click the big X in the upper left corner to close.
7. The vendor's results should load automatically.  
8. Find the test bar labeled: _Document Registry - CAT Folder Tests_
9. If the bar is green then the test is passed.

## And for the Lifecycle tests...

The procedure is identical, just select the _CAT Lifecycle_ option at the top instead of _CAT Folder_.
