## TEST CASES

1. Go to *HipTest*: https://hiptest.net/app/projects/69435/test-plan/folders/409056
2. Choose a ~High Severity~ scenario for automation.
	* i.e. **severity:s0**, **severity:s1**, **severity:s2**,  **severity:s3**, **severity:s4**
	    [[MSI/mftf/severity-tags.png]]
3. Add the "**AutomationStatus**" tag to the scenario in HipTest.
	* i.e. **AutomationStatus:InProgress**
	    [[MSI/mftf/automation-status.png]]
4. Create a *ZenHub* issue under the Epic, “ ~MFTF Test Coverage~”: https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/450
	1. ZenHub Title format: **[Feature-Story] Test Title**
		* i.e.  **[Configuration-DeleteSources] Source deleted from Manage Sources grid by Delete mass action by Admin user.**
	2. Add the following information to the ZenHub issue:
		* **HipTest**: https://hiptest.net/app/projects/XXXXX/test-plan/folders/XXXXXX/scenarios/XXXXXXX
		* **GitHub Repo**: https://github.com/magento-engcom/msi/tree/XXX-Repo-Name
		* **Test Path in MSI Repo**: `[MODULE_NAME]/Test/Functional/Test/TEST_NAME.xml`
	3. Add ZenHub link to HipTest Description:
		* **ZenHub Ticket**: https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/XXXX
5. Once the Test Case is Automated replace the ZenHub label with “**Automated**”.
	* i.e. **AutomationStatus:Automated**
6. **IF** your automation is blocked by a pending MFTF enhancement, add the ZenHub label "**PendingAutomation**".
	* i.e. **AutomationStatus:PendingAutomation**