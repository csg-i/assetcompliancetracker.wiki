# Welcome to the Asset Compliance Tracker (ACT)

ACT! is a web-based tool used to house information for build specifications and port usage as well as measure compliance to those specifications.  Platform teams enter Operating System specifications and Application Teams enter Application specifications including selecting the associated OS specification and assigned servers/nodes to the App Spec.  Chef Compliance provides reporting for the adherence to the specifications on the servers and email notifications notify Owners of unassigned servers and compliance failures.

Here is a graphical illustration of the [Overview](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/Overview.JPG)

Screenshots:
* [Dashboard](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/Dashboard.JPG)
* [Dashboard - Director Score](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/DirectorScore.JPG)
* [Node Search](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/NodeSearch.JPG)
* The Specification is created using a wizard that consists of 3-4 steps which are very similar for both OS and Application specs.  The number of steps in the wizard is determined by the Operating System selected. Windows has 4 steps (Overview, Features, Applications, Ports), Linux/Unix has 3 steps (Overview, Packages, Ports) and Other has 2 steps (Overview, Ports) 
* [Add New Specification Step 1](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/CreateStep1.png)
* [Add New Specification Step 2](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/CreateStep2.png)
* [Add New Specification Step 3](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/CreateStep3.png)
* [Add New Specification Step 4](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/CreateStep4.png)
* [Specification Search and Step 1](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/SpecSearch.JPG)
* [Edit Specification Step 2](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/EditSpecStep2.JPG)
* [Edit Specification Step 3](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/EditSpecStep3.JPG)
* [Edit Specification Step 4](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/EditSpecStep4.JPG)
* The Compliance Review gathers and displays data from Chef for Nodes associated to the Specification for a given environment.  Using the Nodes menu option, search for a Node.  The middle button on the search results opens the Compliance Review results.  Each failure item is listed and indicates why it failed as well as suggestions on how to resolve it.  
[Compliance Review](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/ComplianceReview.JPG)

For detailed information, here is a [PowerPoint](https://github.com/csg-i/assetcompliancetracker/blob/master/Doc/ACT%20Overview%20-%20Open%20Source.pptx) that walks you though the ACT GUI.
