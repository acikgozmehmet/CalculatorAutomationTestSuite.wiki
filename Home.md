# How to Create a Test Automation Project with SpecFlow and ExtentReports
## Mehmet Acikgoz
***

## Installation and Setup

### Installing SpecFlow consists of two steps:

1. Install the Visual Studio Extension
   Open Visual Studio 

   Click on Extensions/Manage Extensions

   Type "Specflow for Visual Studio 2019" in the search box, then download it.

   Rebbot Visual Studio so that VSIX Istaller will kick of to complete the installation 



2. Set up your Visual Studio project to work with SpecFlow

	Create a Unit Test Project (.NET Framework) and name it "CalculatorAutomationTestSuite"

	Right click on the solution/project and select Manage NuGet Pacakges to install the following packages (use the search filed to filter the search results)

		* SpecFlow

		* SpecFlow.Nunit (This is important to see the BDD-style tests in TestExplorer. If it is not installed we will get the following error message in TestExplorer)

	         OneTimeSetUp: BoDi.ObjectContainerException : Interface cannot be resolved: TechTalk.SpecFlow.UnitTestProvider.IUnitTestRuntimeProvider('nunit')

		* NUnit (We will use theNunit testing framework during the project)
	
		* NUnit3TestAdapter (Since we use NUnit, This is important to see the BDD-style tests in TestExplorer
	
		* SpecFlow.Tools.MsBuild.Generation (This is important to see the BDD-style tests in TestExplorer. If it is not installed via NuGet Pacakage manager, we will not be able to see the tests in TestExplorer)

		* ExtentReports



3. Create "Features" folder by right-clicking on the project Add/New Folder

    Add a Feature File

	You now need to add a feature file to your specifications project that outlines a specific feature and includes a test scenario:


	Right-click on your specifications project and select Add | New Item from the popup menu.

	Select SpecFlow Feature File (restrict the entries by entering “SpecFlow” in the search field), give it a meaningful name (e.g. “Calculator.feature”) and click on Add.


	Note: Do not choose one of the feature files with a language in the name, as these files do not contain the skeleton code we will be using.


	The feature file is added to your specification project. It includes a default scenario for adding two numbers. 


4. Create "Steps" folder by right-clicking on the project Add/New Folder

	Create CalculatorSteps.cs file

	Create Hooks.cs file 


![CalculatorAutomationGenarelProjectView.png](https://github.com/acikgozmehmet/CalculatorAutomationTestSuite/blob/master/Documentation/CalculatorAutomationGenarelProjectView.png)


5. Executing Tests

	Build your solution.

	Select Test | Windows | Test Explorer to open the Test Explorer:
	TestExplorerInitialStatus

	Scenarios are displayed with their plain text scenario title instead of a generated unit test name.

	Click on Run All to run your test.


Finally, you will be able to check out the test results in html files in the "Reports" directory after you execute the test. 

![ExtentReportWiev1.png](https://github.com/acikgozmehmet/CalculatorAutomationTestSuite/blob/master/Documentation/ExtentReportWiev1.png)

![ExtentReportWiev2.png](https://github.com/acikgozmehmet/CalculatorAutomationTestSuite/blob/master/Documentation/ExtentReportWiev2.png)



References :

https://specflow.org/getting-started/